## CABLE Known Problems



This page is a place to post the CABLE problems that are reported by the CABLE users and have not been resolved 



### CABLE OFFLINE

#### Problem

 * When running CABLE (serial version) on Mac OSX 10.7.X and OSX 10.9.X, inconsistent results may be produced in repetitive runs. 

 * CABLE2.0 introduced the flag cable_user%CABLE_RUNTIME_COUPLED but this was not listed in the example cable.nml so it was easy to miss setting it. The flag defaults to false which causes the snow scheme to be reinitialised with every restart of the coupled model. For atmosphere only runs, the flag should also be set true if you want the run to take snow fields from the start dump for a new run (CRUN behaviour is fine and will not reinitialise in atmosphere only cases). See #43 for more information. (30/01/14)
 
 * We are investigating a potential issue with the dry condition changes described in #24 when running with CASA-CNP including interactive LAI. The issue (low GPP/LAI) appears to be manifesting in the offline version but not in ACCESS runs. (30/01/14)
