```julia      
using JuMP
tsp = Model(solver = CbcSolver())

@variable(tsp, 0 <= x[i in 1:n, j in 1:n] <= 1, Bin)    
@variable(tsp, 0 <= y[i in 1:n, j in 1:n] <= n-1, Int)
    
@constraint(tsp, assigni[j in 1:n], sum(x[i, j] for i in 1:n; i≠j) == 1)
@constraint(tsp, assignj[i in 1:n], sum(x[i, j] for j in 1:n; j≠i) == 1)     
@constraint(tsp, link[i in 1:n, j in 1:n; i≠j], y[i,j] <= (n-1)*x[i,j])
@constraint(tsp, originy, sum(y[1,j] for j in 2:n) == n-1)
@constraint(tsp, flow[j in 2:n], sum(y[i,j] for i in 1:n; i≠j) 
                                 -sum(y[j,k] for k in 1:n; k≠i) == 1)
 
@objective(tsp, Min, sum(c[i,j]*x[i,j] for i in 1:n, j in 1:n))     

status = solve(tsp)
println("Objective value: ", getobjectivevalue(tsp))
````
