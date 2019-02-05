```julia
@axis(model, I, 1:nb_products) 
# lower_bound indicates the minimum number of solutions that must 
# be return for each index of the axis; for suymmetry indices, 
# the lower boud is defined for over the sum of the symmetric indices

@variable(model, x[i in I, t in 1:nb_periods] >= 0)

@variable(model, y[i in I, t in 1:nb_periods], Bin)

@constraint(model, singleMode[t in 1:nb_periods],
        sum (y[i, t] for i in I) <= 1)

@constraint(model, setup[i in I, t in 1:nb_periods],
        x[i, t] - D * y[i, t] <= 0)

@constraint(model, cov[i in I, t in 1:nb_periods],
        sum (x[i, tau] for tau in 1:t) >= sum (d[i, tau] for tau in 1:t))

@objective(model, Min, sum(c[k,a] * x[k,a] for k in K, a in 1:nb_arcs) +
        sum(h[k,o,t] * y[k,o,t] for k in K, o in O, t in 1:nb_periods))

# setting decomposition (uses only axes defined with @axis)
@dantzig_wolfe_decomposition(model, I)
````