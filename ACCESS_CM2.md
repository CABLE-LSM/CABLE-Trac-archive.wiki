This is a working document to describe plans and testing for the CABLE configuration for ACCESS-CM2, the next version of the ACCESS coupled model which is expected to participate in CMIP6.

## Configuration of CABLE for ACCESS-CM2

A number of alternative parameterisations have been added to CABLE over recent years. There are also a number of known limitations to our current CABLE configuration. In planning for ACCESS-CM2, it is helpful to prioritise and systematically test different CABLE configurations and parameter settings to determine an appropriate CABLE configuration for CMIP6 simulations. Systematic testing requires some means of determining what constitutes a better simulation. It is anticipated that the majority of testing will be in atmosphere-only ACCESS cases and can utilise the UMPLOT package.
Key metrics that should be checked include
 * energy balance
 * water balance
 * ...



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


## Alternate parameterisations/parameters for testing (generally simpler changes first)
###  1.	Runoff speed
 * allows runoff speed to be influenced by altitude/topography
 * Coding complete and in trunk
 * Switch: cable_user%l_new_runoff_speed
 * Testing for ACCESS1.3 needs to be repeated since impact might be different with ACCESS-CM2 climate/configuration
 * #48 notes addition of switch, no ticket to describe code change?

### 2.	Roughness for bare soil
 * Soil roughness length changed from Z0=1.e-6 to z0=A*min(1.,LAI) + 1.e-4. This allows soil roughness to vary from 1.e-4 for deserts to 1.e0-3 for areas with vegetation cover.
 * Coding complete and in trunk
 * Switch: cable_user%l_new_roughness_soil
 * Testing has been done with ACCESS1.3. 
 * Confirm result with ACCESS-CM2, then recommend this switch defaults to true rather than false
 * #30, #48

### 3. FWSOIL parameterisation
 * CABLE provides 3 options for calculating soil water uptake efficiency, ‘standard’, ‘non-linear extrapolation’, ‘Lai and Ktaul’ (based on Lai and Katul 2000). ACCESS1.4 uses ‘standard’. Lai and Katul version performed better (especially combined with hydraulic redistribution for offline site tests, Li et al, JGR, 2012)
 * Coding: complete and in trunk
 * Switch: cable_user%FWSOIL_SWITCH
 * Testing: Need to confirm what offline testing has been done. No ACCESS tests to date.

### 4.	Hydraulic redistribution
 * description
 * Coding: in trunk but hard-wired to veg types 2 and 7. Generalise so that user selects which pfts applied to.
 * Switch: redistrb
 * Testing: ACCESS1.3 tests were promising. Need to repeat, checking more pfts, and interaction with FWSOIL parameterisation (3) and froot distribution (5). NB. I (Martin) think a bit of care needs to be taken with testing here, there were some odd results when this was switched on in offline, single-point comparisons (EucFACE experiment).
  
### 5.	froot
 * froot is fixed in ACCESS across all pfts, offline calculates froot from rootbeta and soil depth (and may have problems for rootbeta>0.978). It would be good to reconcile across versions and have the ability for ACCESS to have pft dependent root depths
 * Coding: work required
 * Switch:
 * Testing:
 * #7, #40

### 6.	Code changes being evaluated to fix occasional anomalous model behaviour
 * minimum wind speed

### 7.	LAI
 * For prescribed LAI, ACCESS currently uses the same LAI for all pfts in one grid-cell. It would be good to test a LAI dataset with pft differentiation. Need to also explore prognostic LAI option, if ACCESS-CM2 was to be run with carbon cycle on.
 * No coding required. Requires new vegfunc ancillary file.
 * No switch required
 * Testing:

### 8. SLI
 * alternate soil scheme, includes litter layer and potentially isotopes. Well developed for offline, regional work. Some testing for offline global.
 * Coding: additional work required for ACCESS use
 * Switch: cable_user%SOIL_STRUC
 * Testing: major change – will require extensive testing
 * NB: need to compare integration time between SLI and soilsnow
 * #18

### 9.	CASA-CNP
 * Assuming CMIP6 does prescribed CO2 runs again, would we aim to run ACCESS-CM2 with carbon cycle on? Would need to have more effective method for spinning up carbon pools.

### 10. Groundwater
 * Development happening at UNSW. Need to assess suitability and benefit for ACCESS applications.
 * Coding: under development

### Other ARCCSS development
 * Medlyn stomatal conductance, #56
 * Customised soil respiration functions, #42

## Non-vegetated tiles
ACCESS1.4 currently models lakes as permanently wet bare ground and urban as grassland. Need to assess priority of adding new component models for non-vegetated tiles and where code should be placed in CABLE repository.
	
### A.	Lakes
 * Proposal is to use M. Thatcher lakes scheme
 * Coding: Marcus has update to code that would need to go into ACCESS1.4, assuming minimal work required. How much work is required to add lakes code to UM8.5+? 
 * Testing required, including consideration of how complex scheme needs to be for climate context

### B.	Urban
 * aTEB code
 * Probably not a high priority for climate (N96) runs but something would be needed as go to higher resolution (e.g. NWP).  
 * Coding: not in any ACCESS version presently?

