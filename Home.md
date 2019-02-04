We will consider 3 possible modeling for some cutting stock variants with multiple subproblems. None of these is implemented, but are presented only for the sake of discussion #.

The considered modeling alternatives are:

- Modeling N  : No indices for separating multiple subproblems (the old way)
- Modeling A  : Special indices for separating multiple subproblems
- Modeling AM : Modeling 2 + the mapping suggested by Eduardo (as expressions http://www.juliaopt.org/JuMP.jl/dev/expressions/)
- Modeling ?? : ???

The considered variants are:

- Standard 1D Cutting Stock
  - [modeling N](Standard_CS_ModelingN)
  - [modeling A](Standard_CS_ModelingA)
  - [modeling AM](Standard_CS_ModelingAM)
- 1D Cutting Stock with different sheet sizes
  - [modeling A](CS_1D_Different_Sizes_ModelingA)
- 1D Cutting Stock with penalties for items not covered
  - [modeling A](CS_1D_Penalties_ModelingA)
- 2D Bin packing
  - [modeling A](BinPacking_2D_ModelingA)
- Production Planning with uncertainties
  - [modeling A](Prod_Plan_Uncertain_ModelingA)

