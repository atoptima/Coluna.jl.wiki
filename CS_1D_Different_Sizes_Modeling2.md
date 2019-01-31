## Model writing

```julia    
K = [symetry_indices(model, max = max_nb_patterns[s]) for s in 1:nb_sizes]
# K is the implicit description of 1:max_nb_patterns
# value(K) is the explicit describtion of 1:nb_patterns after the model is solved
    
@variable(model, 0 <= x[s in 1:nb_sizes, k in K[s], o in 1:nborders] <= orders[o].demand, Int)
    
@variable(model, 0 <= y[s in 1:nb_sizes, k in K[s]] <= 1, Bin)
    
@constraint(model, cov[o in 1:nborders],
        sum(x[s, k, o] for s in 1:nb_sizes, k in K[s]) >= orders[o].demand)
     
@constraint(model, knp[s in 1:nb_sizes, k in K[s]],
        sum(x[s, k, o] * orders[o].width for o in 1:nborders)
        <= y[s, k] * stocksheetswidth )
 
@objective(model, Min, sum(y[s, k] for s in 1:nb_sizes, k in K[s]))
     
# setting Dantzig Wolfe composition
counter = 1
sp_ids = Dict{Int}()
for s in 1:nb_sizes, k in K[s]
    sp_ids[s,k] = counter
    counter += 1
end
function model_decomp_func(name, key)
  if name == :cov
      return 0
  else
      return sp_ids[key[1], key[2]] # which is not an int but an IdenticalBlockIndex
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




