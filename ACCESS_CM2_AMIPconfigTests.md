

## AMIP Configurations to test
As part of the development process a new recommended CABLE configuration for ACCESS should be defined.  CABLE has many different parametrization options, such that not every new switch can be tested independently in AMIP simulations.



AMIP simulations to test #176 (https://trac.nci.org.au/trac/cable/ticket/176) in a default/fixed format provide a chance to test what we feel 'default' should be.
Please add your thoughts below on what should be tested or included in a default AMIP test).

## *mrd561:*

### Default Configuration #176 tests
```
soil_struc=default
fwsoil=Haverd2013
gs_switch=medlyn
litter=.true.
rev_corr=.true.
l_revised_coupling=.true.  !if possible
```

### Alternate Configurations to test

```
soil_struc=default
gw_model=true
or_evap=true
gs_switch=medlyn
fwsoil=Haverd2013
litter=.true.
rev_corr=.true.
l_revised_coupling=.true.  !if possible
```

## *Jhan: * 

### Default Configuration  
*This is what is in the Coupled Run at present
```
cable_user%diag_soil_resp='ON '
cable_user%fwsoil_switch='standard'
cable_user%leaf_respiration='OFF'
cable_user%run_diag_level='BASIC'
redistrb=.false.
satuparam=0.8
wiltparam=0.5
cable_user%cable_runtime_coupled=.TRUE.
cable_user%l_new_reduce_soilevp=.FALSE.
cable_user%l_new_roughness_soil=.FALSE.
cable_user%l_new_runoff_speed=.FALSE.
cable_user%ssnow_potev=''
l_casacnp=.false.
icycle=0
```


