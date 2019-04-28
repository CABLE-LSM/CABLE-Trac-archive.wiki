## Canopy Reflectance (diffuse) [CanopyRefl_dif]

*rad%rhocdf*


This is currently in cable_init_radiation() - pull this out as a separate F().


**CanopyRefl_dif**  = F( 
[rhoch](https://trac.nci.org.au/trac/cable/wiki/jhan/rhoch), 
C%GAUSS_W, 
[xk](https://trac.nci.org.au/trac/cable/wiki/jhan/xk), 
[ExtCoeff_dif](https://trac.nci.org.au/trac/cable/wiki/jhan/radextkd) 
)

Where ExtCoeff_dif = Extinction Coefficient (diffuse)
and C%Gauss_w is a constant that needs to be imported

In terms of the formerly named variables:

rad%rhocdf = F( 
[rhoch](https://trac.nci.org.au/trac/cable/wiki/jhan/rhoch), 
C%GAUSS_W, 
[xk](https://trac.nci.org.au/trac/cable/wiki/jhan/xk), 
[rad%extkd](https://trac.nci.org.au/trac/cable/wiki/jhan/radextkd) 
)

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.2/RestructureAlbedoPlan)
