___wooooo Minutes wooooooo___

Items to clarify/change/add in code:
1. Lara needs to calculate beta_abs and beta_sca values for chosen abundances for cells in the grid. 
2. We need to figure out how to account for photons moving between grids. Possible approach: allow photons that leave the sides to come back? (Wilf should edit this sentence in case Lara has misunderstood). Lara will clarify modelling approach with Giovanna; griz size, location, boundary conditions for transit. 
3. Lara will clean up/add rigour to the overleaf write-up.


Questions to answer about methodology:
(ALIS METHOD)
All of the following questions Lara has sent in an email to the authors of the ALIS paper.
1. Which pdf to use for drawing tau? why the factor of beta_sca in eqn2?

2. (Importance sampling step) Deciding which wavelength, lamda_c, to use as the computational wavelength corresponding to the scattering coefficient that is used to sample the photon free path. How is this chosen and what are the considerations? Are you looking for a set of photon paths which traverses most of the grid, or which converge more quickly towards the detector?

3.Grid: what sort of grid size is used to model what sort of atmospheric size?

4.In your choice of probability density function in eq 2 why is there multiplication by beta_sca?
When you calculate the absorption weight at each scattering order, do you take the exponential of the integral of beta_abs over the whole path that the photon has travelled since it started? Or just the distance it has travelled since the last point of scattering (scattering order)?

(GENERALLY)
1. How best to model an atmosphere? Since we would like to eventually implement in taurex which is 1D - best way to account for the boundaries of the grid? Surface/top/sides of atmosphere. Account for photons leaving and entering grid from surrounding grid? What region should one grid cover? Will ask Giovanna. 



General Notes:
