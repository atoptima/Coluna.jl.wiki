## Model writing

```julia    
@index_set(model, K, 1:max_nb_patterns, model_symmetry = true)
# K only an implicit description of 1:max_nb_patterns since symmetric is true
# compact_value(K) is the explicit describtion of 1:nb_patterns after the model is solved
# iterating on compact value(K) will only yield the subset of K used in the solution
    
@variable(model, 0 <= x[k in K, o in 1:nborders] <= orders[o].demand, Int)
    
@variable(model, 0 <= y[k in K] <= 1, Bin)
    
@constraint(model, cov[o in 1:nborders],
        sum(x[k, o] for k in K) >= orders[o].demand)
     
@constraint(model, knp[k in K],
        sum(x[k, o] * orders[o].width for o in 1:nborders)
        <= y[k] * stocksheetswidth )
 
@objective(model, Min, sum(y[k] for k in K))
     
# setting Dantzig Wolfe composition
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




