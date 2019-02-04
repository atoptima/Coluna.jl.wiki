## Model writing

```julia    
@axis(model, K, 1:max_nb_patterns, symmetry = true)
# K only an implicit description of 1:max_nb_patterns since symmetry is true.
# iterating through K is exactly the same as iterating on 1:max_nb_patterns.
# iterating on compact_value(K) will only yield the subset of K used in the solution.
# if symmetry = false, all identical blocks will be actually created.
    
@variable(model, 0 <= x[k in K, o in 1:nborders] <= orders[o].demand, Int)
    
@variable(model, 0 <= y[k in K] <= 1, Bin)
         
@constraint(model, knp[k in K],
        sum(x[k, o] * orders[o].width for o in 1:nborders)
        <= y[k] * stocksheetswidth )

@expression(model, z[o in 1:nborders], sum(x[k, o] for k in K))

@constraint(model, cov[o in 1:nborders], z[o] >= orders[o].demand)
 
@objective(model, Min, sum(y[k] for k in K))
     
# setting Dantzig Wolfe composition (uses only axes defined with @axis)
@dantzig_wolfe_decompostion(model, K)    
````

## Accessing solution 

### Basic way 

```julia
for k in K
    for o in 1:nborders
        @show value(x[k, o])
    end
end
for o in 1:nborders
    @show value(z[o])
end
```
### Intermediate way

```julia
for k in active_indices(K)
    for o in 1:nborders
        @show value(x[k, o])
    end
end
for o in 1:nborders
    @show value(z[o])
end
```

### Advanced way

```julia
for k in unique_active_indices(K)
    @show multiplicity(k)
    for o in 1:nborders
        @show value(x[k, o])
    end
end
for o in 1:nborders
    @show value(z[o])
end
```





