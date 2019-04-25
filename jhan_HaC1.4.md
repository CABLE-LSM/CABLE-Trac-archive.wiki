# HaC 1.4 

It was intended the HaC 1.3 only include certain changes. However it was found that in order to accomodate these changes - many more were required.

JULES - IO -> control() -> surf_couple_*() -> CABLE

The first of these  -> surf_couple_*() routines is surf_couple_radiation().

surf_couple_radiation() -> cable_rad_main() - etc. The required variables to be returned are:

land_albedo,   & ! GridBoxMean albedo per rad band (row_length,rows,4) [land_albedo_ij]
alb_surft,        & ! albedo per rad band per tile (land_pts, ntiles, 4) [alb_surft]

actually we can aggregate alb_surft anywhere to create land_albedo so we only need one thing back from CABLE really, alb_surft.

So to get alb_surft, alb_tile it is called in CABLE, we UNPACK from the calculated we unpack the variables formerly known as rad%reffdf and rad%reffbm.

These are simply the direct beam and diffuse components describing the Effective Surface Reflectance considering:

 
