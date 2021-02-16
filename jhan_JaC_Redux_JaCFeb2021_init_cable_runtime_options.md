## init_cable_runtime_options()
The switches in here require a thorough review as what is left in here was used in testing, some switches set/hard-wired locally CABLE

```
!Beginning of default namelist decs. Much as veg/soil params were
!data (review  for LFRiC)
USE cable_runtime_opts_mod ,ONLY: cable_user
USE cable_runtime_opts_mod ,ONLY: satuparam
USE cable_runtime_opts_mod ,ONLY: wiltparam

IMPLICIT NONE

!call def_cable_runtime_opts()
!USE declared in here cable_runtime_opts_mod ,ONLY : cable_user
!already declared with a size no need to allocate
!call alloc_cable_state
!grab these from the read values as with the params
!in the first instance HW here

cable_user%fwsoil_switch='standard'
cable_user%gs_switch='medlyn'
cable_user%soil_thermal_fix = .TRUE.
cable_user%ssnow_potev='HDM'
```
