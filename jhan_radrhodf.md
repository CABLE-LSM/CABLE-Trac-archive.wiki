## rad%rhocdf

**canopy reflectance - diffuse**

This is currently in cable_init_radiation() - pull this out as a separate F().


rad%rhocdf = F( 
[rhoch](https://trac.nci.org.au/trac/cable/wiki/jhan/rhoch), 
C%GAUSS_W, 
[xk](https://trac.nci.org.au/trac/cable/wiki/jhan/xk), 
[rad%extkd](https://trac.nci.org.au/trac/cable/wiki/jhan/radextkd) 
)

where C%Gauss_w is a constant that needs to be imported

Rename Refl_dif

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.2/RestructureAlbedoPlan)
