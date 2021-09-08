
### The Community Atmosphere Biosphere Land Exchange (CABLE) land surface model

# [QuickGuide Quick Guide]


# User Guide for CABLE-3.0 (in prep)

 1. [CableUserGuide/Introduction INTRODUCTION]
 1. [CableUserGuide/GettingCable GETTING CABLE]
   1. [CableUserGuide/GettingCable Using svn to download CABLE from the repository]
   1. [CableUserGuide/GettingCable CABLE-AUX]
   1. [CableUserGuide/GettingCable CABLE Tools]
 1. [CableUserGuide/Offline CABLE: offline]
   1. [CableUserGuide/Offline Building CABLE]
     1. [CableUserGuide/Offline *build.ksh* and *Makefile_offline* for serial version of CABLE]
     1. [CableUserGuide/Offline *build_mpi.ksh* and *Makefile_mpi* for parallel version of CABLE]



[User Guide for CABLE-2.0](https://trac.nci.org.au/trac/cable/wiki/CableUserGuide/CABLE2_User_Guide)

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

 1. [CableUserGuide/Introduction INTRODUCTION]
 1. [CableUserGuide/GettingCable GETTING CABLE]
   1. [CableUserGuide/GettingCable Using svn to download CABLE from the repository]
   1. [CableUserGuide/GettingCable CABLE-AUX]
   1. [CableUserGuide/GettingCable CABLE Tools]
 1. [CableUserGuide/Offline CABLE: offline]
   1. [CableUserGuide/Offline Building CABLE]
     1. [CableUserGuide/Offline *build.ksh* and *Makefile_offline* for serial version of CABLE]
     1. [CableUserGuide/Offline *build_mpi.ksh* and *Makefile_mpi* for parallel version of CABLE]
   1. [CableUserGuide/Offline Running CABLE]
     1. [CableUserGuide/Offline Executing *cable**]
     1. [CableUserGuide/Offline *run.ksh* and multiple-sites]
     1. [CableUserGuide/Offline *Single-site vs global grid*]
     1. [CableUserGuide/Offline Executing *cable-mpi**]
 1. [CableUserGuide/AccessUm CABLE: ACCESS/UM]
   1. [CableUserGuide/AccessUm Building CABLE for the UM]
   1. [CableUserGuide/AccessUm Building the UM with CABLE]
     1. [CableUserGuide/AccessUm The UMUI, $CABLE_AUX and .kshrc]
     1. [CableUserGuide/AccessUm Example UMUI Jobs]
   1. [CableUserGuide/AccessUm Running the UM with CABLE]
   1. [CableUserGuide/AccessUm CABLE output from ACCESS simulations]
 1. [CableUserGuide/Configuration CABLE configuration]
   1. [CableUserGuide/Configuration Input files]
     1. [CableUserGuide/Configuration Namelist file]
     1. [CableUserGuide/Configuration Vegetation parameter file]
     1. [CableUserGuide/Configuration Soil parameter file]
     1. [CableUserGuide/Configuration Surface forcing data / vegetation and soil ancillary files]
     1. [CableUserGuide/Configuration Meteorological forcing – offline CABLE only]
     1. [CableUserGuide/Configuration Restart file]
   1. [CableUserGuide/Configuration Warnings]
   1. [CableUserGuide/Configuration Model spin-up – offline only]
   1. [CableUserGuide/Configuration CASA-CNP set up]
 1. [CableUserGuide/ModelCode THE CABLE MODEL CODE]
   1. [CableUserGuide/ModelCode Fortran files in CABLE subdirectories]
   1. [CableUserGuide/ModelCode Coupling of CABLE to the UM]
   1. [CableUserGuide/ModelCode Making changes to the CABLE code with version control]
 1. [CableUserGuide/EndMatter Known Issues]
 1. [CableUserGuide/EndMatter Acknowledgements]
 1. [CableUserGuide/EndMatter References]
 1. [CableUserGuide/Appendices Appendix A: Vegetation types used in example files]
 1. [CableUserGuide/Appendices Appendix B: CABLE parameters]
 1. [CableUserGuide/Appendices Appendix C: Variables to be initialized]
 1. [CableUserGuide/Appendices Appendix D: Output data available for offline simulations]
 1. [CableUserGuide/Appendices Appendix E: STASH variables used by CABLE]
 1. [CableUserGuide/Appendices Appendix F: Example netcdf header of meteorological forcing file with land compression]
# Attachments

- [Raupach-etal-1997-Soil-Canopy-Atmosphere-Model.pdf](file:///g/data/tm70/trac/data/trac/cable/files/attachments//CableUserGuide/Raupach-etal-1997-Soil-Canopy-Atmosphere-Model.pdf)
