Less the detail in entireity:

In **surf_couple_radiation()** we call **tile_albedo_cable()**. 
From here we call **cable_rad_main()**. 

We pass the Zenith angle of the sun, the total downward shortwave, and the spatial bare soil albedo soil_alb.

We want back the albedo. land_albedo_ij, alb_surft, land_alb

```
   call surf_couple_radiation()
```
