## Reconciling with chages already made in HaC:

Excluding CABLE which is entirely added and util directory which have no modifications in the CMIP6 version

```
control
initialisation
params  
```
```
io - has no modifications in the CMIP6 version but does in HaC
```
```
science 
```

**control/**

Modifications in CMIP6 version:

```
jules_surface_types_mod.F90
lsm_switches_mod.F90
surf_couple_explicit_mod.F90 
surf_couple_extra_mod.F90 
surf_couple_implicit_mod.F90 
surf_couple_radiation_mod.F90 
```

Modifications in HaC version:

```
shared/jules_surface_types_mod.F90
shared/lsm_switches_mod.F90
shared/surf_couple_explicit_mod.F90
shared/surf_couple_extra_mod.F90
shared/surf_couple_implicit_mod.F90
shared/surf_couple_radiation_mod.F90
shared/switches.F90 
standalone/control.F90
standalone/update/update_derived_variables.inc
standalone/update/update_mod.F90
```


Comparing modifications in CMIP6 to HaC Versions of surf_couple* routines:

[surf_couple_explicit_mod.CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset/10448/main/branches/dev/Share/vn10.6_CABLE/src/control/shared/surf_couple_explicit_mod.F90?old=5314&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_explicit_mod.F90) 
vs 
[surf_couple_explicit_mod.HaC](https://code.metoffice.gov.uk/trac/jules/changeset/14158/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC1/src/control/shared/surf_couple_explicit_mod.F90?old=13068&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_explicit_mod.F90) 


[surf_couple_extra_mod.CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset/8877/main/branches/dev/Share/vn10.6_CABLE/src/control/shared/surf_couple_extra_mod.F90?old=5314&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_extra_mod.F90) 
vs
[surf_couple_extra_mod.HaC](https://code.metoffice.gov.uk/trac/jules/changeset/14158/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC1/src/control/shared/surf_couple_extra_mod.F90?old=13068&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_extra_mod.F90)
 

[surf_couple_implicit_mod.CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset/8296/main/branches/dev/Share/vn10.6_CABLE/src/control/shared/surf_couple_implicit_mod.F90?old=5277&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_implicit_mod.F90)
vs
[surf_couple_implicit_mod.HaC](https://code.metoffice.gov.uk/trac/jules/changeset/14158/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC1/src/control/shared/surf_couple_implicit_mod.F90?old=13068&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_implicit_mod.F90) 


[surf_couple_radiation_mod.CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset/10024/main/branches/dev/Share/vn10.6_CABLE/src/control/shared/surf_couple_radiation_mod.F90?old=5231&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_radiation_mod.F90) 
vs
[surf_couple_implicit_mod.HaC](https://code.metoffice.gov.uk/trac/jules/changeset/14158/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC1/src/control/shared/surf_couple_radiation_mod.F90?old=13068&old_path=main%2Ftrunk%2Fsrc%2Fcontrol%2Fshared%2Fsurf_couple_radiation_mod.F90) 


Modifications in CMIP6 version:

```
shared/allocate_jules_arrays.F90
um/read_jules_namelists_mod.F90
um/surf_couple_read_namelists_mod.F90
```

Modifications in HaC version:

```
shared/allocate_cable_arrays.F90
standalone/ancillaries/init_ancillaries.inc
standalone/ancillaries/init_ancillaries_mod.F90
standalone/ancillaries/init_cable.inc
standalone/grid/init_model_grid.inc
```


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/ModificationsToJULES)
