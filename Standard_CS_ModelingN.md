## Model 

```julia
  @variable(model, 0 <= x[o in 1:nborders] <= xub[o])

  @variable(model, y, Bin)

  @constraint(model, cov[o in 1:nborders], x[o] >= orders[o].demand)

  @constraint(model, knp,
      sum(x[o] * orders[o].width for o in 1:d.nborders)
      - y * stocksheetswidth <= 0)

  @objective(model, Min, y)

  # setting Dantzig Wolfe composition: one subproblem per machine
  function csp_decomp_func(name, key)
      if name == :cov
          return 0
      else
          return 1
      end
  end
  Coluna.set_dantzig_wolfe_decompostion(model, csp_decomp_func)

  # setting pricing cardinality bounds
  card_bounds_dict = Dict(1 => (0,max_nb_patterns))
  Coluna.set_dantzig_wolfe_cardinality_bounds(model, card_bounds_dict)
`````

