

## AMIP Configurations to test
As part of the development process a new recommended CABLE configuration for ACCESS should be defined.  CABLE has many different parametrization options, such that not every new switch can be tested independently in AMIP simulations.



AMIP simulations to test #176 (https://trac.nci.org.au/trac/cable/ticket/176) in a default/fixed format provide a chance to test what we feel 'default' should be.
Please add your thoughts below on what should be tested or included in a default AMIP test).

### Default Configuration #176 tests
mrd561: 
```
soil_struc=default
fwsoil=Haverd2013
gs_switch=medlyn
litter=.true.
rev_corr=.true.
l_revised_coupling=.true.  !if possible
```

### Alternate Configurations to test
mrd561: 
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

