Just noting comments from email discussions along the way:


```
Exactly – without the need to calculate land_alb in cable_rad_driver we have everything we need from the ancillaries/restart file to call our albedo code on the first time step – indeed we can get rid of JULES’ tile_albedo code from the CABLE branch (noting that we will need to do something about albobs_sc_ij).
```
