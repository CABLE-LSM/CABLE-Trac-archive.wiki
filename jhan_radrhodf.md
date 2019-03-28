## rad%rhocdf

canopy reflectance - diffuse

This is currently in cable_init_radiation() - pull this out as a separate F().


rad%rhocdf = F( 
[rhoch](https://trac.nci.org.au/trac/cable/wiki/jhan/rhoch), 
[C%GAUSS_W](https://trac.nci.org.au/trac/cable/wiki/jhan/CGauss_w), 
[xk](https://trac.nci.org.au/trac/cable/wiki/jhan/xk), 
[rad%extkd](https://trac.nci.org.au/trac/cable/wiki/jhan/radextkd) 
)


!xk = SPREAD(xphi1, 2, 3) / SPREAD(cos3, 1, mp) + SPREAD(xphi2, 2, 3)

!xphi1

!xphi1 = 0.5 - veg%xfang * (0.633 + 0.33 * veg%xfang)

!xphi2

!xphi2 = 0.877 * (1.0 - 2.0 * xphi1)

!cos3

!cos3 = COS(C%PI180 * (/ 15.0, 45.0, 75.0 /))

!H!rad%exkd

!fn(C%GAUSS_W, xk, xvlai2, canopy%vlaiw) !xvlai2 = SPREAD(canopy%vlaiw, 2, 3)


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.2/RestructureAlbedoPlan)
