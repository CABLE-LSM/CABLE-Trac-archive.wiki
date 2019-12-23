# Uber Quick Guide

  1. svn checkout https://trac.nci.org.au/svn/cable/tags/CABLE-2.3.4_Tumbarumba
  2. cd CABLE-2.3.4_Tumbarumba/offline
  3. ./build.ksh
  4. ./cable

The CABLE executable (./cable) is configured via the namelist cable.nml. By default the provided cable.nml points to 4-year meteorological forcing from the [Tumbarumba](http://sites.fluxdata.org/AU-Tum/) fluxnet site. NB: spinning up the model has been switched off in cable.nml (spinup=.FALSE.)


**'Note:** 
**CABLE-2.3.4** is an older version of CABLE that has been widely used.

A more recent default is being set up. 


Adjacent to this tagged version are tags of the versions of CABLE used in CMIP6 models, ACCESS-CM2 and ACCESS-ESM1.5. 

ACCESS-ESM1.5 uses  a version of CABLE based on CABLE-2.3.4.

ACCESS-CM2  uses  a version of CABLE that is closer to the HEAD of the trunk at the time of writing (December 2019).
