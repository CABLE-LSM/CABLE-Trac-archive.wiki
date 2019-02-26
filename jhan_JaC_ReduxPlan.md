# JaC Redux Plan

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

The science code along each of the 4 pathaways has not entirely been edited to reflect necessary changes - even those identified in ACCESS-CM2.

## General Stages

The general plan from my perspective would be to gradually replace HaC with JaC and submit those replaced parts. 
This can be further broken down into four MileStones.

  *  GS 1 - Replace/ Submit JULES high level code that controls IO and IO related initializations (NOT model initializations). Technically this ammounts to changes before we even get to surf_couple_*() rotines.

  *  GS 2 - USE and include everything here needed to pass on to CABLE. From this point onwards the only changes on JULES side should be the addition of _cable versions of JULES science routines and/or the modification of argument lists and subsequent declarations. This will somewhat overlap with CABLE side changes (MS 4).

  *  GS 3 - Modification of routines (_cable or otherwise) following ACCESS-CM2 and reviewed. 

  *  GS 4 - CABLE side changes 


These GSs will have some degree of overlap. 


### Working together in the Repository

I suggest our working process should  in general follow:

  1. We svn copy the trunk@HEAD to Share/JaC_rXX

  2. We svn copy the Share/JaC_rXX to $USERID/

  3. We merge back only our work into Share/JaC_rXX that is destined to be submitted.

I will sync the trunk@HEAD into HaC and do the same as above. 

### Action Items

My thinking is that given his experience with the front end routines Danny is probably better placed to work on MS1 and MS2. 
My thinking is that  MS1 should be achieved before we proceed to the radiation call. In so doing all of the variables we have been discussing that need to be initialized for this call (i.e %wb etc) will be there waiting AND in the right way, through ancillaries and namelists - not by arbitratily initializing. 

'''Perhaps this is our next submission (I'll call it submission_799+1)


M2 might then be the radiation call first.

Meanwhile I'll work on M3 and M4 in HaC and try to meet up with you with relevant changes to the radiation pathway. 

Then **submission_799+2** wouuld be the radiation pathway changes - subsets of M2, M3 and M4.



[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux)
