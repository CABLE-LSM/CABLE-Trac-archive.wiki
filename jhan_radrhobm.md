rad%rhocbm 

canopy reflectance - direct beam

This is currently in cable_init_radiation() - pull this out as a separate F().

rad%rhocdf = F( rhoch, C%GAUSS_W, xk, rad%extkd )

where C%Gauss_w is a constant that needs to be imported

Previous
