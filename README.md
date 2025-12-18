# Some-causal-bounds
This repository contains code for deriving causal bounds in a setting with an ill-defining exposure level and a setting with a partially contaminated IV

The derivation of causal bounds is done with the causaloptim package in R, by modifying the response functions for the outcome in basic causal models. 

In the case that the IV is partially contaminated, the derivation of bounds is aided by the use of the normaliz program (https://www.normaliz.uni-osnabrueck.de/), 
which enables parallelization of the bound derivation. 

Bounds are obtained in an imperfect randomized trial setting with and without an observed binary covariate, in particular allowing for one ill-defining exposure level of three total levels 
or a partially contaminated IV for that same level. Other than the exposure and the potential binary covariate, the causal model has a binary IV, unmeasured confounders, and a three-level ordinal outcome. 
