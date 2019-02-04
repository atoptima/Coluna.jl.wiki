## Model writing

```julia    
@axis(model, K, 1:max_nb_packs, symmetry = true)
@axis(model, P[k in K], 1:max_nb_strip_per_pack, symmetry = true)    
    
@variable(model, 0 <= z[k in K] <= 1, Bin) # pack k is used

@variable(model, 0 <= y[k in K, p in P[k]] <= 1, Bin) # strip p of pack k is used 

@variable(model, 0 <= w[k in K, p in P[k]] <= 1) # width of strip p of pack k

@variable(model, 0 <= x[k in K, p in P[k], o in 1:nborders] <= 1, Int)
    
@constraint(model, cov[o in 1:nborders],
        sum(x[k, p, o] for k in K, p in P) >= 1)

@constraint(model, order_knp[k in K, p in P],
        sum(x[k, p, o] * orders[o].height for o in 1:nborders) 
        <= y[k, p] * strip_height)

@constraint(model, strip_width[k in K, p in P, o in 1:nborders],
        w[k, p] >= x[k, p, o] * orders[o].width)
     
@constraint(model, strip_knp[k in K],
        sum(w[k, p] for p in P) <= z[k] * pack_width)
 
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
    for p in P
        for o in 1:nborders
            @show value(x[p, k, o])
        end
    end
end
```
### Intermediate way

```julia
for k in active_indices(K)
    for p in active_indices(P[k])
        for o in 1:nborders
            @show value(x[p, k, o])
        end
    end
end
```

### Advanced way

```julia
for k in unique_active_indices(K)
    @show multiplicity(k)
    for p in unique_active_indices(P[k])
        @show multiplicity(p)
        for o in 1:nborders
            @show value(x[p, k, o])
        end
    end
end
```
