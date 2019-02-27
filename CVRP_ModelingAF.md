## Formulation

Let $x_{er}= 1$ if route $r$ is using edge $e$

$$
\begin{array}{rll}

\min  & & \sum_{r,e} c_e x_e^{r}   \\

\sum_{e \in \delta(i)} x_e^{r}  & = & 2 \quad \forall i \\
   x^{r} & \in &  X  \quad \forall r \in R \\

 x^{r}_e & \in & I \! \! N  \quad \forall r \in R, e \in E
 \end{array}
$$

where $X$ defines a Resource Constraint Shortest Path (RCSP)

```julia
G = GraphOfInstance()

@axis(vrp, R, 1:max_routes, identical=true)
@variable(vrp, x[r in R, e in edges(G)] >= 0)
@expression(vrp, y[e in edges(G)], sum(x[r,e] for r in R), Int)
@constraint(vrp, deg[i in nodes(G)], sum(y[e] for e in incidents(G, i)) == 2.0)
@objective(vrp, Min, sum(c[e] * y[e] for e in edges(G)))
@dantzig_wolfe_decomposition(vrp, sp[r in R])

# Building the shortest path pricing oracle
function buildNetwork(subproblem)
  r = getsubproblemid(subproblem)
  net = Network(nb_nodes, source = 1, sink = nb_nodes)
  capacity_res = addmainresource!(net, max_capacity, stepsize = 1)
  for e in edges(G)
     edge_id = add_edge!(net, e, var = x[r,e])
	 edgeconsumption!(net, edge_id, capacity_res, value = conso[e])
  end
  return net
end
generate_rcsp_oracle_for_dw_sp!(vrp, sp, buildNetwork)

# Collecting the solution
for r in active_indices(R)
    for e in edges(G)
        @show value(x[r, e])
    end
end

# Check Integrality
function solutionintegralityCheck(cb)
    x_values = [getvalue(cb, x[r, e]) for r in active_indices(R), e in edges(G)]
    for r in active_indices(R), e in edges(G)
      	if !(x_values[r, e] ∈ [0, 1, 2])
          	 return false
        end
    end
    return true
end
add_solutionintegrality_callback(vrp, solutionintegrality)

# Add cut
function RccCallback(cb)
  y_values = [getvalue(cb, y[e]) for e in edges(G)] # with cb, 
              # the solution value is extracted when requested
  customers_cutset = getCustomersViolatingRCC(G, y_values)
  addusercut(cb, @cut(sum(y[e] for e in incidents(G, customers_cutset)) >=
                      ceil(demand(customers_cutset) / max_capacity)))
end
add_usercut(vrp, RccCallback)


# Building and ad-hoc pricing oracle
function PricingCallback(cb)
    r = getsubproblemid(cb)
    reduced_costs = [getreducedcost(cb, x[r, e]) for e in edges(G)]
    solution_vectors = compute_shortest_qroute(G, reduced_costs)
    for solution in solution_vectors
       	solution_reduced_cost = getreducedcost(cb, sp[r])
        path_x_vector = zeros(Int, length(edges(G)))
        for edge in solution
            path_x_vector[edge] += 1
            solution_reduced_cost += reduced_costs[edge]
        end
        if solution_reduced_cost < - 0.001
            for e in edges(G)
                x[r, e] = path_x_vector[e] 
            end
	    recordsubproblemsolution(cb, sp[r], x[r, :])
        end
    end
end
add_pricing_callback(vrp, sp, PricingCallBack)


```

### Artur's suggestion:

```julia
G = GraphOfInstance()

@axis(vrp, R) # using the default arguments 1:typemax(Int) and identical=true
              # (does identical=false make sense?)
@variable(vrp, x_[r in R, e in edges(G)] >= 0) # I interpret that r is an index for
                                               # lambda variables,
                                               # x_[r,e] is the (constant) value
                                               # assigned to x[e] in the r-th
                                               # subproblem solution, and
                                               # lambda(r) is the multiplicity
                                               # of this solution.
@expression(vrp, x[e in edges(G)], sum(lambda(r) * x_[r,e] for r in R), Int)
@constraint(vrp, deg[i in nodes(G)], sum(x[e] for e in incidents(G, i)) == 2.0)
@objective(vrp, Min, sum(c[e] * x[e] for e in edges(G)))
@dantzig_wolfe_decomposition(vrp, sp[r in R])

# Building the shortest path pricing oracle
function buildNetwork(subproblem)
  # As Issam, I think this is misleading r = getsubproblemid(subproblem)
  net = Network(nb_nodes, source = 1, sink = nb_nodes)
  capacity_res = addmainresource!(net, max_capacity, stepsize = 1)
  for e in edges(G)
     edge_id = add_edge!(net, e, var = x[e])  # although this may seem weird
                                              # internally, it is much more
                                              # intuitive for the external user
	 edgeconsumption!(net, edge_id, capacity_res, value = conso[e])
  end
  return net
end
generate_rcsp_oracle_for_dw_sp!(vrp, sp, buildNetwork)

# Collecting the solution (for CVRP, only the aggregated solution need to be
#                          integral, otherwise special non-robust branch could
#                          be required)
for e in edges(G)
    x_value = 0.0
    for r in active_indices(R)
        x_value += lambda(r) * value(x_[r, e])
    end
    println("x[", e, "]=", x_value)
end

# Check Integrality
function solutionintegralityCheck(cb)
    # Note here that more than max_route r indices may be needed here if some lambda
    # values are fractional
    for e in edges(G)
        x_value = 0.0
        for r in active_indices(R)
            x_value += getlambda(cb, r) * getvalue(cb, x_[r, e])
        end
      	if !(x_value ∈ [0, 1, 2])
            return false
        end
    end
    return true
end
add_solutionintegrality_callback(vrp, solutionintegrality)

# Add cut
function RccCallback(cb)
  x_values = [getvalue(cb, z[e]) for e in edges(G)] # with cb, 
              # the solution value is extracted when requested
  customers_cutset = getCustomersViolatingRCC(G, x_values)
  addusercut(cb, @cut(sum(x[e] for e in incidents(G, customers_cutset)) >= ceil(demand(customers_cutset) / max_capacity)))
end
add_usercut(vrp, RccCallback)


# Building and ad-hoc pricing oracle
function PricingCallback(cb)
    reduced_costs = [getreducedcost(cb, x[e]) for e in edges(G)]
    solution_vectors = compute_shortest_qroute(G, reduced_costs)
    for solution in solution_vectors
       	solution_reduced_cost = getreducedcost(cb, sp)
        path_x_vector = zeros(Int, length(edges(G)))
        for edge in solution
            path_x_vector[edge] += 1
            solution_reduced_cost += reduced_costs[edge]
        end
        if solution_reduced_cost < - 0.001
            r = allocate_new_axis(R)
            for e in edges(G)
                x_[r, e] = path_x_vector[e] 
            end
	    # I think the following line could alternatively replace the previous
            # 4 lines
            # recordsubproblemsolution(cb, sp, path_x_vector)
            # All the 5 lines together seem redundant
        end
    end
end
add_pricing_callback(vrp, sp, PricingCallBack)


```


### Two new suggestions (Guillaume) + Answer to Artur

If the user provides a callback to solve the subproblem, the model does not have to know the original formulation. We can thus use only aggregated variables.

```julia
G = GraphOfInstance()

@axis(vrp, R, Identical) # or @axis(vrp, R) if subproblems are not identical

@variable(vrp, x[e in edges(G)], Int)

@constraint(vrp, deg[i in nodes(G)], sum(x[e] for e in incidents(G, i)) == 2.0)
@objective(vrp, Min, sum(c[e] * x[e] for e in edges(G)))
@dantzig_wolfe_decomposition(vrp, sp[r in R]) 
# @dantzig_wolfe_decomposition(vrp, sp[R]) allowed 

# Building the shortest path pricing oracle
function buildNetwork(subproblem)
  net = Network(nb_nodes, source = 1, sink = nb_nodes)
  capacity_res = addmainresource!(net, max_capacity, stepsize = 1)
  for e in edges(G)
     edge_id = add_edge!(net, e, var = x[e])
	 edgeconsumption!(net, edge_id, capacity_res, value = conso[e])
  end
  return net
end
generate_rcsp_oracle_for_dw_sp!(vrp, sp, buildNetwork)

# Collecting the solution (for CVRP, only the aggregated solution need to be
#                          integral, otherwise special non-robust branch could
#                          be required)
for e in edges(G)
    agg_x_value = 0.0
    for r in active_indices(R)
    agg_x_value += multiplicity(r) * getvalue(x[e], sp[r]) # multiplicity instead of lambda. Value of x[e] in the r-th subproblem
    end
    agg_x_value_alternative = getvalue(x[e]) # aggregated value
    @assert agg_x_value == agg_x_value_alternative
end

# Check Integrality (with aggregated variable)
function solutionintegralityCheck(cb)
    for e in edges(G)
      	!(getvalue(x[e]) ∈ [0, 1, 2]) && return false
    end
    return true
end
add_solutionintegrality_callback(vrp, solutionintegrality)

# Add cut
function RccCallback(cb)
  x_values = [getvalue(x[e]) for e in edges(G)]
  customers_cutset = getCustomersViolatingRCC(G, x_values)
  addusercut(cb, @cut(sum(x[e] for e in incidents(G, customers_cutset)) >= ceil(demand(customers_cutset) / max_capacity)))
end
add_usercut(vrp, RccCallback)

# Building and ad-hoc pricing oracle
function PricingCallback(cb)
    reduced_costs = [getreducedcost(cb, x[e]) for e in edges(G)]
    solution_vectors = compute_shortest_qroute(G, reduced_costs)
    for solution in solution_vectors
       	solution_reduced_cost = getreducedcost(cb, sp)
        path_x_vector = zeros(Int, length(edges(G)))
        for edge in solution
            path_x_vector[edge] += 1
            solution_reduced_cost += reduced_costs[edge]
        end
        if solution_reduced_cost < - 0.001
           recordsubproblemsolution(cb, sp, x, path_x_vector) 
        end
    end
end
add_pricing_callback(vrp, sp, PricingCallBack)
```



In case of user provides the formulation of the subproblem and lets Coluna manage the resolution of subproblems.

```julia
G = GraphOfInstance()

@axis(vrp, R, Identical) # or @axis(vrp, R) if subproblems are not identical

@variable(vrp, z[r in R, e in edges(G)] >= 0)
@expression(vrp, x[e in edges(G)], sum(z[r, e] for r in R), Int) # the sum of x[r, e] is the sum on the routes. If a route has a multiplicity equals 2, you should imagine that they are 2 routes in this sum.

@constraint(vrp, deg[i in nodes(G)], sum(x[e] for e in incidents(G, i)) == 2.0)

# Subproblem constraint
@variable(vrp, cvrp[r in R], z[r, :] is a CVRP solution) # each route is a CVRP solution

@objective(vrp, Min, sum(c[e] * x[e] for e in edges(G)))

@dantzig_wolfe_decomposition(vrp, sp[r in R]) 
# @dantzig_wolfe_decomposition(vrp, sp[R]) allowed

# Collecting the solution (for CVRP, only the aggregated solution need to be
#                          integral, otherwise special non-robust branch could
#                          be required)
for e in edges(G)
    agg_x_value = 0.0
    for r in active_indices(R)  # Note : if solution is fractional, it is projected on the original formulation (so r <= nb_max_routes)
        agg_x_value += multiplicity(r) * getvalue(z[r, e])
    end
    @assert agg_x_value == getvalue(x[e]) # aggregated value
end

# Check Integrality (with aggregated variable)
function solutionintegralityCheck(cb)
    for e in edges(G)
      	!(getvalue(x[e]) ∈ [0, 1, 2]) && return false
    end
    return true
end
add_solutionintegrality_callback(vrp, solutionintegralitycheck)

# Add cut
function RccCallback(cb)
  x_values = [getvalue(x[e]) for e in edges(G)]
  customers_cutset = getCustomersViolatingRCC(G, x_values)
  addusercut(cb, @cut(sum(x[e] for e in incidents(G, customers_cutset)) >= ceil(demand(customers_cutset) / max_capacity)))
end
add_usercut(vrp, RccCallback)

```




