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
@variable(vrp, x[r in R, e in edges(G)], Int)
@constraint(vrp, deg[i in nodes(G)], sum(x[r,e] for e in incidents(G, i)) == 2.0)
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
```
