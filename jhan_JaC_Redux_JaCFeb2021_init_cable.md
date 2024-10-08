## init_cable(frac_surft)

```
!subrs
USE def_cable_grid_mod,       ONLY: def_cable_grid
USE init_cable_params_mod,    ONLY: init_cable_params
USE init_cable_state_mod,     ONLY: init_cable_state
USE init_cable_runtime_opts_mod, ONLY: init_cable_runtime_options
!data (single scalar)
USE cable_types_mod,          ONLY: mp

IMPLICIT NONE

real,intent(in) :: frac_surft(:,:)

! Declare/allocate/initialize - params,progs,state vars for CABLE
```

[[CALL init_cable_runtime_options|jhan_JaC_Redux_JaCFeb2021_init_cable_runtime_options]]() ` ! allocates_initializes veg_soil from vegin_soilin`

[[CALL def_cable_grid|jhan_JaC_Redux_JaCFeb2021_def_cable_grid]](mp)  ` ! init. #active tiles,define mask for active tiles` 

[[CALL init_cable_params|jhan_JaC_Redux_JaCFeb2021_init_cable_params]](mp) 

```
! allocates/initializes veg/soil from vegin/soilin
! params already read from namelist via init_params.inc
```

[[CALL init_cable_state|jhan_JaC_Redux_JaCFeb2021_init_state]](mp)

```
!CALL set_cable_progs() ! alloc/inits - BUT called from init_ancillaries.inc
```
