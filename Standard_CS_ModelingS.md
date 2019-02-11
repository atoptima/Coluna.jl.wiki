Classical CSP (version 1, with explicit mapping)
=================================================

```julia
@define_coluna_model(model)

@add_coluna_subproblem(1, 0, ub, Int)  # Subproblem number, LB, UB, Integer lambda vars 
    
@coluna_variable(model, 1, 0 <= z[o in 1:nborders] <= orders[o].demand, Int)

@coluna_constraint(model, 1, knp, sum(z[o] * orders[o].width for o in 1:nborders) <= stocksheetswidth )
             
@coluna_variable(model, 0, x[o in 1:nborders], Int)

for o in 1:nborders
	coluna_map_master_var_to_sp(model, x[o], z[o])
end

@coluna_objective(model, Min, model.w)

@coluna_constraint(model, 0, cov[o in 1:nborders], x[o] >= orders[o].demand)

solve(model)

for p in model.P[1] 
	@show value(model.lambda[1], p)
        for o in 1:nborders
		@show value(z[o], p)
	end
end
```



Classical CSP (version 2, using subproblem vars in the master with implicit unitary mapping
===========================================================================================

```julia
@define_coluna_model(model)
@add_coluna_subproblem(1, 0, ub, Int)  # Subproblem number, LB, UB, Integer lambda vars 
    
@coluna_variable(model, 1, 0 <= z[o in 1:nborders] <= orders[o].demand, Int)

@coluna_constraint(model, 1, knp, sum(z[o] * orders[o].width for o in 1:nborders) <= stocksheetswidth )
             
@coluna_objective(model, Min, model.w)

@coluna_constraint(model, 0, cov[o in 1:nborders], z[o] >= orders[o].demand)

solve(model)

for p in model.P[1] 
	@show value(model.lambda[1], p)
        for o in 1:nborders
		@show value(z[o], p)
	end
end
```
