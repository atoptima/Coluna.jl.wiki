## Model writing

```julia    
@axis(model, K, 1:max_nb_patterns, symmetry = true)
    
@variable(model, 0 <= x[k in K, o in 1:nborders] <= orders[o].demand, Int)
    
@variable(model, 0 <= p[k in K, o in 1:nborders] <= orders[o].demand, Int)

@variable(model, 0 <= y[k in K] <= 1, Bin)
    
@constraint(model, cov[o in 1:nborders],
        sum(x[k, o] + p[k, o] for k in K) >= orders[o].demand)
     
@constraint(model, knp[k in K],
        sum(x[k, o] * orders[o].width for o in 1:nborders)
        <= y[k] * stocksheetswidth)
 
@objective(model, Min, sum(y[k] for k in K) + 
                       sum(p[k,o] * penalties[o] for k in K, o in 1:nborders))
     
# setting Dantzig Wolfe composition (uses only axes defined with @axis)
@dantzig_wolfe_decompostion(model, K)    
````

## Accessing solution 

### Non compact way

```julia
for k in K
    for o in 1:nborders
        @show value(x[o, k])
    end
end
```
### Compact way

```julia
for k in compact_value(K) # to access only the k's defining unique knapsack solutions.
    @show multiplicity(k)
    for o in 1:nborders
        @show value(x[o, k])
    end
end
```




