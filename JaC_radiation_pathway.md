CABLE uses the downward shortwave (SW) in "4-bands". These are the both the direct and diffuse components of the VISible and Near-Infrared bands. 

Offline CABLE uses a Spitter() function to split the total SW forcing into these four bands.
Coupled to the UM, we utiize the SW computed by the far more sophisticated radiation scheme used in the atmospheric model.

To evaluate the net downward shortwave (the UM at least) the 4-band albedo is needed. CABLE computes this albedo explicitly, however some variables describing the "state" of the land are used in evluating the albedo. 
In the UM, the land is not called until further along in the timestep, and so these needed variables are not yet defined at the point where the albedo is needed. 
In ACCESS1.3 and ACCESS-CM2 we accepted this oversight as it only affects the first timestep of the simulation. Again using pseudo-code

```
if( .NOT. first_timestep)
   call surf_couple_radiation()
```

A pre-requisite of the model being accepted into the JULES repository is that reproducability be maintained. 
i.e. A simulation of 2 days, whether the 2 days is done all at once or whether it is done as 1 day simullated, followed by a 2nd day, should give exactly the same results.   
Therefore this previosly accepted oversight needs to be corrected and the radiation pathway to CABLE called on the first timestep.

[Further detailed discussion follows:](https://trac.nci.org.au/trac/cable/wiki/JaC_radiation_pathway_1)

It is thought at this time that the Spitter() function can be employed again it was previously in UM(JULES)version 8.5 to split the forced downward shortwave.

[Previous](https://trac.nci.org.au/trac/cable/wiki/JacTechnicalReview_surf_couple_rad)
[     Home](https://trac.nci.org.au/trac/cable/wiki/JaC)
