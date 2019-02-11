We will consider 3 possible modeling for some cutting stock variants with multiple subproblems. None of these is implemented, but are presented only for the sake of discussion #.

The considered modeling alternatives are:

- Modeling N  : No indices for separating multiple subproblems (the old way)
- Modeling S  : Using explicit subproblems in the model
- Modeling A  : Special indices for separating multiple subproblems
- Modeling AM : Modeling A + a algebric mapping (as expressions http://www.juliaopt.org/JuMP.jl/dev/expressions/)
- Modeling AF : Modeling A + a functional mapping suggested by Eduardo
- Modeling B  : Using Bilinear expression in master constraints to model the multiplicity by a specific user variable


The considered variants are:

- CVRP
  - [modeling N](CVRP_ModelingN)
  - [modeling A](CVRP_ModelingA)
- Standard 1D Cutting Stock
  - [modeling N](Standard_CS_ModelingN)
  - [modeling S](Standard_CS_ModelingS)
  - [modeling A](Standard_CS_ModelingA)
  - [modeling AM](Standard_CS_ModelingAM)
  - [modeling AF](Standard_CS_ModelingAF)
  - [modeling B](Standard_CS_ModelingB)
- 1D Cutting Stock with different sheet sizes
  - [modeling A](CS_1D_Different_Sizes_ModelingA)
- 1D Cutting Stock with penalties for items not covered
  - [modeling A](CS_1D_Penalties_ModelingA)
- Lot sizing
  - [modeling A](Lot_Sizing_ModelingA)
- Production Planning with uncertainties
  - [modeling A](Prod_Plan_Uncertain_ModelingA)
- 2D Bin packing
  - [modeling A](BinPacking_2D_ModelingA)