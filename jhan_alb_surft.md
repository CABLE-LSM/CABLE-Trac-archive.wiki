## alb_surft

We get alb_surtf by UNPACKing the calculated variables describing the effective surface reflectance, **EffSurfRefl_beam(dif)** l (formerly known as rad%reffdf and rad%reffbm).



The direct beam and diffuse components describing the Effective Surface Reflectance are computed slightly differently than they were previously [see cbl_albdo.F90], however scientifically identical to the previous calculation.

In general we require the  Canopy Reflectance [CanopyRefl_beam(dif)], and the Canopy Transmittance [CanopyTransmit_beam(dif)] (diffuse/beam),

The surface albedo (considering that their  may be snow present. AlbSnow (formerly snow%albsoilsn) and knowledge of the sunlit/vegetated status of the site (sunlit_veg_mask ).

We compute the  Canopy Reflectance (formerly  rad%rhocbm [beam] rad%rhocdf [dif] in cbl_albedo.F90)

We compute the  Canopy Transmittance (formerly  rad%cexpkbm [beam] rad%cexpkdm [dif] in cbl_albedo.F90)




The surface albedo (considering that their  may be snow present (AlbSnow - formerly snow%albsoilsn) and knowledge of the sunlit/vegetated status of the site (sunlit_veg_mask ).
 

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhHaC1.4)
