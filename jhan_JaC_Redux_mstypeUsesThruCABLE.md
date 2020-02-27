## Instance of mstype uses in CABLE-JAC

cable_pack_mod.F90:USE cable_surface_types_mod,  ONLY: mstype, ice_cable_soil
```
control/shared/cable_surface_types_mod.F90:INTEGER, parameter :: mstype=9      ! # total no of soil types
params/shared/cable_params_mod.F90:USE cable_surface_types_mod, ONLY : mstype  ! # of soil tyeps (currently=9)
science_cable/misc/cable_carbon.F90:         met_type, mp, mvtype, ms, mstype
science_cable/misc/cable_carbon.F90:    REAL, DIMENSION(mstype) ::                                                  &
util/cable_temp/cable_define_types.F90:       mstype,& ! total # soil types,         from input
util/cable_temp/cable_soil_params.F90:   USE cable_def_types_mod, ONLY : mstype
control/cable/initialization/cable_um_init_subrs.F90:   USE cable_def_types_mod, ONLY : ms, mstype, mp, r_2
```

## Instance of mstype uses in CABLE-TraC.nci.org.au
```
offline/cable_initialise.F90:    ok = NF90_INQ_VARID(ncid_rin,'mstype',mstypeID)
offline/cable_iovars.F90:  USE cable_def_types_mod, ONLY : r_2, mvtype, mstype
offline/cable_mpimaster.F90:             ! MPI: mvtype and mstype send out here instead of inside master_casa_params
offline/cable_mpiworker.F90:             ! MPI: mvtype and mstype send out here instead of inside worker_casa_params
offline/cable_output.F90:    !    INTEGER, INTENT(IN) :: mstype
offline/cable_parameters.F90:            + landpt(i)%nap - 1)) > mstype)) THEN
core/biogeochem/cable_iovars_CMIP6.F90:  USE cable_def_types_mod, ONLY : r_2, mvtype, mstype
core/biogeochem/casa_cable.F90:!  INTEGER, INTENT(IN)    :: mstype ! Number of soil types
core/biogeophys/cable_carbon.F90:         met_type, mp, mvtype, ms, mstype
core/biogeophys/cable_define_types.F90:       mstype,& ! total # soil types,         from input
core/utils/cable_soil_params.F90:   USE cable_def_types_mod, ONLY : mstype
```
