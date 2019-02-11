## Model writing

```julia    
@axis(model, K, 1:max_nb_patterns, symmetry = true)
    
@variable(model, 0 <= x[k in K, o in 1:nborders] <= orders[o].demand, Int)
    
@variable(model, 0 <= y[k in K] <= 1, Int)
    
@constraint(model, cov[o in 1:nborders],
        sum(x[k, o] * y[k] for k in K) == orders[o].demand)
     
@constraint(model, knp[k in K],
        sum(x[k, o] * orders[o].width for o in 1:nborders)
        <= stocksheetswidth )
 
@objective(model, Min, sum(y[k] for k in K))
     
# setting Dantzig Wolfe composition (uses only axes defined with @axis)
@dantzig_wolfe_decomposition(model, K)    
````

## Accessing solution 


```julia
for k in unique_active_indices(K)
    @show value(y[k])
    for o in 1:nborders
        @show value(x[k, o])
    end
end
```


