## Formulation

Let $x_{er}= 1 $ if route $r$ is using edge $e$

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
@constraint(vrp, deg[i in nodes(G)], sum(x[r,e] for e in incidents(G, i), r in R) == 2.0)
@objective(vrp, Min, sum(c[e] * x[r,e] for r in R, e in edges(G)))

@dantzig_wolfe_decomposition(vrp, sp[r in R])


# Function to build the pricing oracle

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

function RccCallback(cb)
  y_values = [getvalue(cb, y[e]) for e in edges(G)] # with cb solution value is extracted when requested
  customers_cutset = getCustomersViolatingRCC(G, y_values)
  addusercut(cb, @cut(sum(y[e] for e in incidents(G, customers_cutset)) >= ceil(demand(customers_cutset) / max_capacity)))
end
add_usercut_callback(vrp, RccCallback)

function NodeSolutionIntegralityCallback(cb)
    x_values = [getvalue(cb, x[r, e]) for r in active_indices(R), e in edges(G)]
    for r in active_indices(R), e in edges(G)
      	if !(x_values[r, e] ∈ [0, 1, 2])
          	 return false
        end
    end
    return true
end
add_nodesolutionintegrality_callback(vrp, NodeSolutionIntegralityCallback)

function PricingCallBack(cb)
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
        	addcolumn(cb, x[r, :], path_x_vector)
        end
    end
end
add_pricing_callback(vrp, sp, PricingCallBack)
```
Vitor: Maybe function `addcolumn` is not appropriate, that would mean that the pricing is in charge of managing the columns. The oracle should be an MOI solver, which has implemented functions 'MOI.get(sp_solver, PrimalSolution())` and so on. This way the interface towards the sp solver inside Coluna will keep the same no matter what solver is behind.
