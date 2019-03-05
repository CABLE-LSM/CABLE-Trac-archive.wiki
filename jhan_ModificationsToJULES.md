Modifications to JULES folllowing JULES Directory Structure under src/: 


```
CABLE
control
initialisation
io
params  
science -   
util
```


CABLE - totally added

control - [changeset](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=10448%40main%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fcontrol&old=5314%40main%2Ftrunk%2Fsrc%2Fcontrol)

initialisation - [changeset](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=8296%40main%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Finitialisation&old=5314%40main%2Ftrunk%2Fsrc%2Finitialisation)

io - NOTHING

params - [changeset](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=7907%40main%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fparams&old=4035%40main%2Ftrunk%2Fsrc%2Fparams)

science - [changeset](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=12778%40main%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience&old=5314%40main%2Ftrunk%2Fsrc%2Fscience)

util  - NOTHING




ignoring changes to river-routing, We examine the modifications more closely in each directory:


Reconciling with chages already made in HaC:

control/:

jules_surface_types_mod.F90 (6 diffs)
lsm_switches_mod.F90
surf_couple_explicit_mod.F90 (5 diffs)
surf_couple_extra_mod.F90 (4 diffs)
surf_couple_implicit_mod.F90 (5 diffs)
surf_couple_radiation_mod.F90 (4 diffs)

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



 "_cable" files are in the first instance a copy of their JULES counterpart (IN PATHWAYS)


**radiation**

tile_albedo_cable compared to tile_albedo_jls:
https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fradiation%2Ftile_albedo_jls.F90&old=10024&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fradiation%2Ftile_albedo_cable.F90&new=10024

**extra**

surf_hydrol_jls: [difference](https://code.metoffice.gov.uk/trac/jules/changeset/8213/main/branches/dev/Share/vn10.6_CABLE/src/science/soil/surf_hyd_jls.F90?old=5278&old_path=main%2Ftrunk%2Fsrc%2Fscience%2Fsoil%2Fsurf_hyd_jls.F90)

soil/hydrol_cable.F90
[difference](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsoil%2Fhydrol_jls.F90&old=10001&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsoil%2Fhydrol_cable.F90&new=10001)

**implicit**

surface/im_sf_pt2_cable.F90
[difference](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fim_sf_pt2_jls.F90&old=10534&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fim_sf_pt2_cable.F90&new=10534)

surface/sf_impl2_cable.F90
[difference](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_impl2_jls.F90&old=12778&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_impl2_cable.F90&new=12778)

surface/screen_tq_cable.F90
[difference](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fscreen_tq_jls.F90&old=7909&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fscreen_tq_cable.F90&new=7909)

**explicit**

surface/sf_expl_cable.F90
[difference](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_jls.F90&old=10447&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_cable.F90&new=10447)

surface/physiol_cable.F90 - not actually called so leave it out of HaC

surface/sf_exch_cable.F90
[https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_jls.F90&old=10583&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_cable.F90&new=10583](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_jls.F90&old=10583&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_cable.F90&new=10583)

surface/sf_flux_cable.F90
[difference](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_flux.F90&old=9650&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_flux_cable.F90&new=9650)

