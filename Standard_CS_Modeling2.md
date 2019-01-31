## Model writing

```julia    
K = symetry_indices(model, max = max_nb_patterns)
# K is the implicit description of 1:max_nb_patterns
# value(K) is the explicit describtion of 1:nb_patterns after the model is solved
    
@variable(model, 0 <= x[k in K, o in 1:d.nborders] <= d.orders[o].demand, Int)
    
@variable(model, 0 <= y[k in K] <= 1, Bin)
    
@constraint(model, cov[o in 1:d.nborders],
        sum(x[k, o] for k in K) >= d.orders[o].demand)
     
@constraint(model, knp[k in K],
        sum(x[k, o] * d.orders[o].width for o in 1:d.nborders)
        <= y[k] * d.stocksheetswidth )
 
@objective(model, Min, sum(y[k] for k in K))
     
# setting Dantzig Wolfe composition: one subproblem per machine
function model_decomp_func(name, key)
  if name == :cov
      return 0
  else
      return key[1] # which is not an int but an IdenticalBlockIndex
  end
end
Coluna.set_dantzig_wolfe_decompostion(model, model_decomp_func)
     
# setting pricing cardinality bounds (NOT NEEDED ANYMORE)
# card_bounds_dict = Dict(1 => (0, max_nb_patterns))
# Coluna.set_dantzig_wolfe_cardinality_bounds(model, card_bounds_dict)
````

## Accessing solution 

### Non compact way

```julia
for k in K
    for o in 1:d.nborders
        @show value(x[o, k])
    end
end
```
### Compact way

```julia
for k in compact_value(K) # to access only the k's defining unique knapsack solutions.
    @show multiplicity(k)
    for o in 1:d.nborders
        @show value(x[o, k])
    end
end
```




