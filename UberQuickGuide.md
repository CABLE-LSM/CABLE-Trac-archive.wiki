# Uber Quick Guide

  1. svn checkout https://trac.nci.org.au/svn/cable/tags/CABLE-2.3.4_Tumbarumba
  2. cd CABLE-2.3.4/offline
  3. ./build.ksh
  4. ./cable

The CABLE executable (./cable) is configured via the namelist cable.nml. By default the provided cable.nml points to 4-year meteorological forcing from the [Tumbarumba](http://sites.fluxdata.org/AU-Tum/) fluxnet site. NB: spinning up the model has been switched off in cable.nml (spinup=.FALSE.)
