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



*science/*
Modifications in CMIP6 version:

```
science/ changes require further digging:
radiation/tile_albedo_cable.F90
river_routing/shared/riv_intctl-riv_ic1a.F90 (4 diffs)
river_routing/shared/riv_rout-river1a.F90 (6 diffs)
soil/hydrol_cable.F90
soil/surf_hyd_jls.F90 (1 diff)
surface/im_sf_pt2_cable.F90
surface/physiol_cable.F90
surface/screen_tq_cable.F90
surface/sf_exch_cable.F90
surface/sf_expl_cable.F90
surface/sf_flux_cable.F90
surface/sf_impl2_cable.F90

```

Modifications in HaC version:

```
radiation/tile_albedo_cbl_mod.F90
soil/hydrol_cable_mod.F90.cm2
soil/hydrol_cbl_mod.F90
surface/sf_exch_cbl_mod.F90
surface/sf_expl_cbl.F90
surface/sf_impl2_cbl.F90
```

**radiation**

tile_albedo_cable compared to tile_albedo_jls:
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fradiation%2Ftile_albedo_jls.F90&old=10024&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fradiation%2Ftile_albedo_cable.F90&new=10024)
vs


**extra**

surf_hydrol_jls: [CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset/8213/main/branches/dev/Share/vn10.6_CABLE/src/science/soil/surf_hyd_jls.F90?old=5278&old_path=main%2Ftrunk%2Fsrc%2Fscience%2Fsoil%2Fsurf_hyd_jls.F90)
vs

soil/hydrol_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsoil%2Fhydrol_jls.F90&old=10001&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsoil%2Fhydrol_cable.F90&new=10001)
vs

**implicit**

surface/im_sf_pt2_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fim_sf_pt2_jls.F90&old=10534&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fim_sf_pt2_cable.F90&new=10534)
vs

surface/sf_impl2_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_impl2_jls.F90&old=12778&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_impl2_cable.F90&new=12778)
vs

surface/screen_tq_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fscreen_tq_jls.F90&old=7909&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fscreen_tq_cable.F90&new=7909)
vs

**explicit**

surface/sf_expl_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_jls.F90&old=10447&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_cable.F90&new=10447)
vs

surface/physiol_cable.F90 - not actually called so leave it out of HaC

surface/sf_exch_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_jls.F90&old=10583&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_cable.F90&new=10583)
vs

surface/sf_flux_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_flux.F90&old=9650&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_flux_cable.F90&new=9650)
vs


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/ModificationsToJULES)
