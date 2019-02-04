We will consider 3 possible modeling for some cutting stock variants with multiple subproblems. None of these is implemented, but are presented only for the sake of discussion #.

The considered modeling alternatives are:

- Modeling1 : No indices for separating multiple subproblems (the old way)
- Modeling2 : Special indices for separating multiple subproblems
- Modeling3 : Modeling 2 + the mapping suggested by Eduardo (as expressions http://www.juliaopt.org/JuMP.jl/dev/expressions/)
- Modeling4 : ???

The considered variants are:

- Standard 1D Cutting Stock
  - [modeling1](Standard_CS_Modeling1)
  - [modeling2](Standard_CS_Modeling2)
  - [modeling3](Standard_CS_Modeling3)
- 1D Cutting Stock with different sheet sizes
  - [modeling2](CS_1D_Different_Sizes_Modeling2)
- 1D Cutting Stock with penalties for items not covered
  - [modeling2](CS_1D_Penalties_Modeling2)
- 2D Bin packing
  - [modeling2](BinPacking_2D_Modeling2)
- Production Planning with uncertainties
  - [modeling2](Prod_Plan_Uncertain)

