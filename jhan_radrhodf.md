## Canopy Reflectance (diffuse) [CanopyRefl_dif]

*rad%rhocdf*


This is currently in cable_init_radiation() - pull this out as a separate F().


**CanopyRefl_dif**  = F( 
[[rhoch|jhan_rhoch]], 
C%GAUSS_W, 
[[xk|jhan_xk]], 
[[ExtCoeff_dif|jhan_radextkd]] 
)

Where ExtCoeff_dif = Extinction Coefficient (diffuse)
and C%Gauss_w is a constant that needs to be imported

In terms of the formerly named variables:

rad%rhocdf = F( 
[[rhoch|jhan_rhoch]], 
C%GAUSS_W, 
[[xk|jhan_xk]], 
[[rad%extkd|jhan_radextkd]] 
)

[[Previous|jhan_HaC1.2_RestructureAlbedoPlan]]
