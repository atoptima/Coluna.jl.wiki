We will consider several possible modelings for some applications. None of these is implemented, but are presented only for the sake of discussion.

The considered modeling alternatives are:

- Modeling N  : No indices for separating multiple subproblems (the old way)
- Modeling S  : Using explicit subproblems in the model
- Modeling A  : Special indices for separating multiple subproblems
- Modeling AM : Modeling A + a algebric mapping (as expressions http://www.juliaopt.org/JuMP.jl/dev/expressions/)
- Modeling AF : Modeling A + a functional mapping and oracle calls
- Modeling B  : Using Bilinear expression in master constraints to model the multiplicity by a specific user variable

A proposal is to develop a syntax that allows Modeling A and B but does not offer Modeling N and S. The motivations for this proposal are:

1) To allow the user to generate a direct MIP formulation for his application to check that his model is correct (this can be done even if the user has described his subproblem as an extended path flow problem, as RCSP can automatically generate the equivalent MIP)

2) To allow the user to test different decompositions of his model without having to modify the code defining the model: the decomposition strategy must be defined independently of the variable and constraint definitions.

3) To allow for a given variable (resp. constraint) to take part in different subproblem without the need of cloning it and introducing constraint to enforce equality between the clone copies. For instance a given variable can be part of both an Dantzig Subproblem and a Benders Subproblem.

4) To prepare the modelling language to handle nested decomposition approaches



The considered variants are:

- CVRP
  - [modeling N](CVRP_ModelingN)
  - [modeling A](CVRP_ModelingA)
  - [modeling AF](CVRP_ModelingAF)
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