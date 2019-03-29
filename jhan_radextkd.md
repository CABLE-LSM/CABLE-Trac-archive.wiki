## rad%exkd

Currently defined in _init_radiation

rad%exkd = F(C%GAUSS_W, xk, xvlai2, canopy%vlaiw) 

where C%GAUSS_W, xk are discussed on previous pages.

canopy%vlaiw - can be computed through subroutine LAI_eff( mp, LAI_pft, HGT_pft, HeightAboveSnow, reducedLAI_due2_snow)

AND

xvlai2 = F( canopy%vlaiw )


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/rhocdf)
