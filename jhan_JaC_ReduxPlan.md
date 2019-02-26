I suspect this page will be subject to frequent editing.

First we will outline our general plan before linking to more detailed, particular action items. 

Our end goal is to have a working CABLE in MOSRS, UM/JULES release cycle.

To this end we first have to get CABLE into JULES standalone release cycle.
NB: This should not be confused with getting CABLE to work in standalone mode. 
We'll differentiate between the two as JaC and HaC. 
JaC being the version of CABLE-JULES available through the release cycle.
HaC being the version of CABLE-JULES that works - but is hacked together and won't make it past review.

Ignoring the suite side changes for the moment, we can consider JaC in two broad development stages.

1. The required changes on the JULES side of the code.
2. The required changes on the CABLE side of the code.

HaC currently does NOT perform correctly from a scientific perspective.

However, both 1 and 2 have been achieved, at least technically. 

The changes on the CABLE side are at this stage limited to changes from the ACCESS-CM2 version  of CABLE to the argument lists to cable_*_main() and cable_*_driver() to not carry CASA-CNP variables, and also a few others such as respiration, stomatal conductance  variables, etc. 
Also the CABLE subroutines USE JULES modules that are available rather than passing arguments around.

The rationale for this was that even apart from variables which are definitely not needed here (CASA-CNP), in this situation everything is forced anyway, i.e. there is no feedback.


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux)
