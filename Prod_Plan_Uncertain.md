## Model

```julia
@axis(model, K, 1:nb_facilities)
@axis(model, O, 1:nb_scenarios)

@variable(model, x[k in K, a in 1:nb_arcs], Bin)

@variable(model, y[k in K, o in O, t in 1:nb_periods] >= 0)

@constraint(model, FlowBalance[k in K, v in 1:nb_vertex],
        sum(x[k, a] for a in A_out(v)) - sum(x[k, a] for a in A_in(v)) == 0)

@constraint(model, Technological[k in K, o in O],
        sum(B[k,a] * x[k, a] for a in 1:nb_arcs) +
        sum(T[k,o,t] * y[k, o,t] for t in 1:nb_periods) <= b[k,o])

@constraint(model, Cov[t in 1:nb_periods, o in O],
        sum(y[k, o, t] for k in K) >= demand[t,o])

@objective(model, Min, sum(c[k,a] * x[k,a] for k in K, a in 1:nb_arcs) +
        sum(h[k,o,t] * y[k,o,t] for k in K, o in O, t in 1:nb_periods))

# setting decomposition (uses only axes defined with @axis)
@dantzig_wolfe_decomposition(model, K)
@benders_decomposition(model, O)
````