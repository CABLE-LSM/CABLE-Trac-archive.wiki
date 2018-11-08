
# JaC - JULES and CABLE


This "project" has been referred to as **JaC** (Jack). So dubbed by pundits at the UK Met Office (UKMO). JULES and CABLE. Personally I prefer the acronym CaJ (Cas-ual). CABLE and JULES. At any rate it refers to the endeavour to intergrate CABLE into JULES in such a way that satisfies the UKMO to the extent that CABLE will be made available with each new release of JULES and ulltimately the Unified Model (UM).  

The model JaC, is envisaged to eventually enable co-opting of various land-surface processes chosen from either the CABLE code or the JULES code. However, in the short to medium term we are focused on delivering CABLE as a self-contained, distinct, alternative choice of Land-Surface Model (LSM).

Here are some further clarifications of the extent to which CABLE will be completelty distinct from JULES. (LINK)




Both of which are complete LSMs in their own right. JULES has always existed as the native LSM within the UM. CABLE has been introduced as an alternative LSM in the UM, featured in CMIP5 (in ACCESS1.3) and scheduled to feature in CMIP6 (in ACCESS-CM2).

Whilst co-opting specific land-surface processes from either the CABLE or JULES might be the long term ambition of the project, the more immediate and achievable goal (albeit still complicated) is to:
Via a simple namelist switch, enable CABLE to be the LSM executed instead of JULES (both standalone and online), whilst using either (standalone) the JULES I/O or (online) the JULES-UM coupling. 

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

 



