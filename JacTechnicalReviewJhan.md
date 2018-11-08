As mentioned above JULES (formerly MOSES) was developed within the UM before it had a standalone option. Perhaps this is a contributing to factor as to why there are multiple calls to the LSM per timestep, even neglecting the further complicating role of ENDGAME dynamics (which calls the LSM twice per timestep [down the implicit pathway]).



 to a Land Surface "model" which can either be run:

 * offline in standalone fashion where atmospheric forcing is provided via file input OR 

 * online, providing the surace boundary conditions over land to the UKMO's Global Circulation Model(GCM), the Unified Model (UM)




Online, JULES points of contact with the UM atmospheric model have been simplified and comprise the surf_couple* routines;


```
surf_couple_radiation()
surf_couple_explicit()
surf_couple_implicit()
surf_couple_extra()
```


which we also refer to as the radiation, explicit, implicit and hydrology (extra) pathways.
