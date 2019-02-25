Less the detail in entireity:

In versions from ACCESS1.3 to CMIP6 we call cable_rad_main()  from a CABLE version of  tile_albedo(),  tile_albedo_cable().

**However,**  previously the variable "land_alb" was one being returned from CABLE. It appears that this variable wasn't being used by the model and was in fact being overwritten anyway, even when calculated explicitly by CABLE. Testing showed that it wasn't necessary to return this variable from CABLE. Further it was found that he downward shortwave was also not a necessary variable to pass to CABLE.

In the JaC implementation we are planning to call cable_rad_main() directly from   
surf_couple_radiation() and bypass  tile_albedo() completely. 

We basically pass:
   * Zenith angle of the sun
   * spatial bare soil albedo soil_alb.

We want back the albedo: 
   * land_albedo_ij 
   * alb_surft 
  
[Previous  ](https://trac.nci.org.au/trac/cable/wiki/JaC_radiation_pathway)[     Home](https://trac.nci.org.au/trac/cable/wiki/JaC)
