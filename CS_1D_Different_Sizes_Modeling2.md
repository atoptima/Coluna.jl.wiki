## Model writing

```julia 
@axis(model, S, 1:nb_sizes)
   
@axis(model, K[s in 1:nb_sizes], 1:max_nb_patterns[s], symmetry = true)
    
@variable(model, 0 <= x[s in S, k in K[s], o in 1:nborders] <= orders[o].demand, Int)
    
@variable(model, 0 <= y[s in S, k in K[s]] <= 1, Bin)
    
@constraint(model, cov[o in 1:nborders],
        sum(x[s, k, o] for s in 1:nb_sizes, k in K[s]) >= orders[o].demand)
     
@constraint(model, knp[s in S, k in K[s]],
        sum(x[s, k, o] * orders[o].width for o in 1:nborders)
        <= y[s, k] * stocksheetswidth )
 
@objective(model, Min, sum(y[s, k] for s in S, k in K[s]))
     
@dantzig_wolfe_decomposition(model, s in S, k in K[s])
````

## Accessing solution 

### Basic way

```julia
for s in S
    for k in K[s]
        for o in 1:nborders
            @show value(x[s, k, o])
        end
    end
end
```

### Intermediate way

```julia
for s in S
    for k in active_indices(K[s])        
        for o in 1:nborders
            @show value(x[s, k, o])
        end
    end
end
```


### Advanced way

```julia
for s in S
    for k in unique_active_indices(K[s]) # "unique" with respect to the solution
        @show multiplicity(k)
        for o in 1:nborders
            @show value(x[s, k, o])
        end
    end
end
```



