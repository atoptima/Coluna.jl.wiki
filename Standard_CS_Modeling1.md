## Model 

```julia
  @variable(csp, 0 <= x[o in 1:d.nborders] <= xub[o])

  @variable(csp, y, Bin)

  @constraint(csp, cov[o in 1:d.nborders], x[o] >= d.orders[o].demand)

  @constraint(csp, knp,
      sum(x[o] * d.orders[o].width for o in 1:d.nborders)
      - y * d.stocksheetswidth <= 0)

  @objective(csp, Min, y)

  # setting Dantzig Wolfe composition: one subproblem per machine
  function csp_decomp_func(name, key)
      if name == :cov
          return 0
      else
          return 1
      end
  end
  Coluna.set_dantzig_wolfe_decompostion(csp, csp_decomp_func)

  # setting pricing cardinality bounds
  card_bounds_dict = Dict(1 => (0,10))
  Coluna.set_dantzig_wolfe_cardinality_bounds(csp, card_bounds_dict)
`````

