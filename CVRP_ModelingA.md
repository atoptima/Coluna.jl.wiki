

## Model

````julia
function max_routes()
  if app[:exact_num_vehicle]
    return (nb_vehicles(d), nb_vehicles(d))
  end
  return (nb_vehicles(d), nb_customers(d))
end

@axis(vrp, R, 1:max_routes, symetry=true)

@variable(vrp, x[r in R, a in A], Int)
@constraint(vrp, deg[c in C], sum(x[r, a] for r in R, a in ia(d, c)) == 2.0)

ArcsObj = vcat(arcs_dep2cust(d), arcs_cust2cust(d))
@objective(vrp, Min, sum(distance(d,a) * x[r, a] for r in R, a in ArcsObj))

@dantzig_wolfe_decomposition(vrp, sp[R])

# Branching priorities of variables
branchingpriority(x, 1, in=:Master)
branchingpriority(x, -1, in=:Own) # default formulation is :Own

# Function to build the RCSP oracle
function rcsp_cvrptw(subproblem)
  # Define network with its resources, and attach x vars to edges
  return network
end
generate_rcsp_oracle_for_dw_sp!(vrp, sp, rcsp_cvrptw)
````

## Solution

````julia
for (idx, val) in enumerate(A)
    value = getvalue(myvars[val])
    if value > 0.5
        println("x[$val]= ", value)
    end
end

for r in active_indices(R)
    @show users_solutions(sp[r])
end
````
