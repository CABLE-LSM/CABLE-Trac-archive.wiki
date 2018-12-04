Less the detail in entireity:

In **surf_couple_radiation()** we call **tile_albedo_cable()**. 
From here we call **cable_rad_main()**. 

We basically pass:
   * Zenith angle of the sun
   * downward shortwave 
   * spatial bare soil albedo soil_alb.

We want back the albedo: 
   * land_albedo_ij 
   * alb_surft 
   * land_alb

**However,** 


```
   call surf_couple_radiation()
```


[Previous  ](https://trac.nci.org.au/trac/cable/wiki/JaC_radiation_pathway)[     Home](https://trac.nci.org.au/trac/cable/wiki/JaC)
