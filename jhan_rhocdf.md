## rad%rhocdf

canopy reflectance - diffuse

This is currently in cable_init_radiation() - pull this out as a separate F().


rad%rhocdf = F( 
[[rhoch|jhan_rhoch]], 
C%GAUSS_W, 
[[xk|jhan_xk]], 
[[rad%extkd|jhan_radextkd]] 
)

where C%Gauss_w is a constant that needs to be imported


[[Previous|jhan_HaC1.2_RestructureAlbedoPlan]]
