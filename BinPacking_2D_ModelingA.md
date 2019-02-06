## Model writing

```julia    
@axis(model, K, 1:max_nb_binds, symmetry = true)
@axis(model, P[k in K], 1:max_nb_strip_per_bin[k], symmetry = true)    
    
@variable(model, 0 <= z[k in K] <= 1, Bin) # bin k is used

@variable(model, 0 <= y[k in K, p in P[k]] <= 1, Bin) # strip p of bin k is used 

@variable(model, 0 <= w[k in K, p in P[k]] <= 1) # width of strip p of bin k

@variable(model, 0 <= x[k in K, p in P[k], o in 1:nbitems] <= 1, Int)
    
@constraint(model, cov[o in 1:nbitems],
        sum(x[k, p, o] for k in K, p in P[k]) >= 1)

@constraint(model, strip_cap[k in K, p in P[k]],
        sum(x[k, p, o] * items[o].height for o in 1:nbitems) 
        <= y[k, p] * bin_height)

@constraint(model, strip_width[k in K, p in P[k], o in 1:nbitems],
        w[k, p] >= x[k, p, o] * items[o].width)
     
@constraint(model, bin_cap[k in K],
        sum(w[k, p] for p in P[k]) <= z[k] * bin_width)
 
@objective(model, Min, sum(z[k] for k in K))
     
# setting Dantzig Wolfe composition (uses only axes defined with @axis)

# here master is set to default value (optional)
@dantzig_wolfe_decompostion(model, K, master = ()) 

# nested decomposition
@dantzig_wolfe_decompostion(model, k in K, p in P[k], master = (k,)) 
````

## Accessing solution 

### Basic way 

```julia
for k in K
    for p in P[k]
        for o in 1:nbitems
            @show value(x[p, k, o])
        end
    end
end
```

### Intermediate way

```julia
for k in active_indices(K)
    for p in active_indices(P[k])
        for o in 1:nbitems
            @show value(x[p, k, o])
        end
    end
end
```


