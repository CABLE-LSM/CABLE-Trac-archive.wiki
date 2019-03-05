**science/**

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
[HaC](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fradiation%2Ftile_albedo_jls_mod.F90&old=14158&new_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fradiation%2Ftile_albedo_cbl_mod.F90&new=14158) 


**extra**

surf_hydrol_jls: [CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset/8213/main/branches/dev/Share/vn10.6_CABLE/src/science/soil/surf_hyd_jls.F90?old=5278&old_path=main%2Ftrunk%2Fsrc%2Fscience%2Fsoil%2Fsurf_hyd_jls.F90)
vs
[HaC](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsoil%2Fhydrol_jls_mod.F90&old=14158&new_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsoil%2Fhydrol_cbl_mod.F90&new=14158)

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
[HaC](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsurface%2Fsf_impl2_jls.F90&old=14158&new_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsurface%2Fsf_impl2_cbl.F90&new=14158)

surface/screen_tq_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fscreen_tq_jls.F90&old=7909&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fscreen_tq_cable.F90&new=7909)
vs

**explicit**

surface/sf_expl_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_jls.F90&old=10447&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_cable.F90&new=10447)
vs
[HaC](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_jls.F90&old=14158&new_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsurface%2Fsf_expl_cbl.F90&new=14158)

surface/physiol_cable.F90 - not actually called so leave it out of HaC

surface/sf_exch_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_jls.F90&old=10583&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_cable.F90&new=10583)
vs
[HaC](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_jls_mod.F90&old=14158&new_path=%2Fmain%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc%2Fscience%2Fsurface%2Fsf_exch_cbl_mod.F90&new=14158)

surface/sf_flux_cable.F90
[CMIP6](https://code.metoffice.gov.uk/trac/jules/changeset?old_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_flux.F90&old=9650&new_path=%2Fmain%2Fbranches%2Fdev%2FShare%2Fvn10.6_CABLE%2Fsrc%2Fscience%2Fsurface%2Fsf_flux_cable.F90&new=9650)
vs



[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/ReconcilingHaC)
