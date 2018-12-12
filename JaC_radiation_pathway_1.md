Less the detail in entireity:

In versions from ACCESS1.3 to CMIP6 we call cable_rad_main()  from a CABLE version of  tile_albedo(),  tile_albedo_cable().

In the JaC implementation we are planning to call cable_rad_main() directly from   
surf_couple_radiation() and bypass  tile_albedo() completely. 

We basically pass:
   * Zenith angle of the sun
   * downward shortwave 
   * spatial bare soil albedo soil_alb.

We want back the albedo: 
   * land_albedo_ij 
   * alb_surft 

**However,** 

```
   call surf_couple_radiation()
```


[Previous  ](https://trac.nci.org.au/trac/cable/wiki/JaC_radiation_pathway)[     Home](https://trac.nci.org.au/trac/cable/wiki/JaC)
