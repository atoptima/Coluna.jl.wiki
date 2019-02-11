
## Model

````julia
@variable(vrp, x[a in A], Int)
@constraint(vrp, deg[c in C], sum(x[a] for a in ia(d, c)) == 2.0)

ArcsObj = vcat(arcs_dep2cust(d), arcs_cust2cust(d))
@objective(vrp, Min, sum(distance(d,a) * x[a] for a in ArcsObj))

dw(cstrname, cstrmid) = (:DW_MASTER, 0)
add_Dantzig_Wolfe_decomposition(vrp, dw)

dw_on_vars(varname, varmid) = (:DW_SP, 0)
add_Dantzig_Wolfe_decomposition_on_variables(vrp, dw_on_vars)

# Multiplicity of the subproblem
function sp_mult(spid, sptype)
  if app[:exact_num_vehicle]
    return (nb_vehicles(d), nb_vehicles(d))
  end
  return (nb_vehicles(d), nb_customers(d))
end
addspmultiplicity(vrp, sp_mult)

# Branching priorities of variables
branchingpriorityinmaster(x, (:DW_SP, 0), 1)
branchingpriorityinsubproblem(x, (:DW_SP, 0), -1)

# Function to build the RCSP oracle
function rcsp_cvrptw(subproblem)
  # Define network with its resources, and attach x vars to edges
  return network
end
generate_rcsp_oracle_for_dw_sp!(vrp, (:DW_SP, 0), rcsp_cvrptw)
````

## Solution

````julia
for (idx, val) in enumerate(A)
    value = getvalue(myvars[val])
    if value > 0.5
        println("x[$val]= ", value)
    end
end
````
