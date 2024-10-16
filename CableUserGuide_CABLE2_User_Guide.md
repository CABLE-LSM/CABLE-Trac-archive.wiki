# User Guide: CABLE-2.0

February 2013

Jhan Srbinovsky, Rachel Law, Bernard Pak

This document describes how to use the v2.0 release of the land surface model, CABLE. It is intended
for both users and developers as a guide to getting started with CABLE. Two major changes are
implemented with CABLE-2.0.

 * CABLE-2.0 officially supports applications of the model in both a stand-alone (*offline*) capacity and
   also coupled to ACCESS (*online*).
 * CABLE-2.0 is being released through a subversion repository hosted by the National
   Computational Infrastructure (NCI) so that future CABLE development can be more easily shared
   across the CABLE community.
 
This document should be read alongside other CABLE documentation, including:
 
 * ***Technical description*** documents that outline the derivation and implementation of equations
   describing the physical processes that CABLE represents
   * Kowalczyk et al., 2006, http://www.cmar.csiro.au/e-print/open/kowalczykea_2006a.pdf
   * Raupach et al. 1997. Soil-Canopy-Atmosphere-Model description (predecessor to CABLE) attached below
   * [Wang et al., 2010](http://www.biogeosciences.net/7/2261/2010/) describes CASA-CNP
   * [Wang et al., 2011](http://www.agu.org/pubs/crossref/2011/2010JG001385.shtml) describes CABLE in the appendix.
 * ***Guidelines for the use and development of CABLE*** describes how CABLE is being managed,
   available at https://trac.nci.org.au/trac/cable/wiki/CableDocuments
 * ***Coding standards*** describes the standards that CABLE code should aim to adhere to, available at
  https://trac.nci.org.au/trac/cable/wiki/CableDocuments.
 * ***Basic benchmarking results from CABLE-2.0,*** available at 
  https://trac.nci.org.au/trac/cable/wiki/CableBenchmarking.

# Document history

26/11/12 Released online at https://trac.nci.org.au/trac/cable/wiki/CableDocuments

4/2/13 Removed references to CABLE sharepoint site (no longer supported), updated information on
accessing code, added information on running MPI version (available from 39e0584109941fcf9fcadbc30747c623523c940e, CABLE trunk)


# Contents

 1. [[INTRODUCTION|CableUserGuide_Introduction]]
 1. [[GETTING CABLE|CableUserGuide_GettingCable]]
   1. [[Using svn to download CABLE from the repository|CableUserGuide_GettingCable]]
   1. [[CABLE-AUX|CableUserGuide_GettingCable]]
   1. [[CABLE Tools|CableUserGuide_GettingCable]]
 1. [[CABLE: offline|CableUserGuide_Offline]]
   1. [[Building CABLE|CableUserGuide_Offline]]
     1. [[*build.ksh* and *Makefile_offline* for serial version of CABLE|CableUserGuide_Offline]]
     1. [[*build_mpi.ksh* and *Makefile_mpi* for parallel version of CABLE|CableUserGuide_Offline]]
   1. [[Running CABLE|CableUserGuide_Offline]]
     1. [[Executing *cable**|CableUserGuide_Offline]]
     1. [[*run.ksh* and multiple-sites|CableUserGuide_Offline]]
     1. [[*Single-site vs global grid*|CableUserGuide_Offline]]
     1. [[Executing *cable-mpi**|CableUserGuide_Offline]]
 1. [[CABLE: ACCESS/UM|CableUserGuide_AccessUm]]
   1. [[Building CABLE for the UM|CableUserGuide_AccessUm]]
   1. [[Building the UM with CABLE|CableUserGuide_AccessUm]]
     1. [[The UMUI, $CABLE_AUX and .kshrc|CableUserGuide_AccessUm]]
     1. [[Example UMUI Jobs|CableUserGuide_AccessUm]]
   1. [[Running the UM with CABLE|CableUserGuide_AccessUm]]
   1. [[CABLE output from ACCESS simulations|CableUserGuide_AccessUm]]
 1. [[CABLE configuration|CableUserGuide_Configuration]]
   1. [[Input files|CableUserGuide_Configuration]]
     1. [[Namelist file|CableUserGuide_Configuration]]
     1. [[Vegetation parameter file|CableUserGuide_Configuration]]
     1. [[Soil parameter file|CableUserGuide_Configuration]]
     1. [[Surface forcing data / vegetation and soil ancillary files|CableUserGuide_Configuration]]
     1. [[Meteorological forcing – offline CABLE only|CableUserGuide_Configuration]]
     1. [[Restart file|CableUserGuide_Configuration]]
   1. [[Warnings|CableUserGuide_Configuration]]
   1. [[Model spin-up – offline only|CableUserGuide_Configuration]]
   1. [[CASA-CNP set up|CableUserGuide_Configuration]]
 1. [[THE CABLE MODEL CODE|CableUserGuide_ModelCode]]
   1. [[Fortran files in CABLE subdirectories|CableUserGuide_ModelCode]]
   1. [[Coupling of CABLE to the UM|CableUserGuide_ModelCode]]
   1. [[Making changes to the CABLE code with version control|CableUserGuide_ModelCode]]
 1. [[Known Issues|CableUserGuide_EndMatter]]
 1. [[Acknowledgements|CableUserGuide_EndMatter]]
 1. [[References|CableUserGuide_EndMatter]]
 1. [[Appendix A: Vegetation types used in example files|CableUserGuide_Appendices]]
 1. [[Appendix B: CABLE parameters|CableUserGuide_Appendices]]
 1. [[Appendix C: Variables to be initialized|CableUserGuide_Appendices]]
 1. [[Appendix D: Output data available for offline simulations|CableUserGuide_Appendices]]
 1. [[Appendix E: STASH variables used by CABLE|CableUserGuide_Appendices]]
 1. [[Appendix F: Example netcdf header of meteorological forcing file with land compression|CableUserGuide_Appendices]]
