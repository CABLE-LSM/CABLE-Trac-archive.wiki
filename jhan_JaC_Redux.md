# JaC Redux

[First read about JaC in general](https://trac.nci.org.au/trac/cable/wiki/jhJaC) - This is the previous page added that is "public". This one is "private".

A revised strategy has been embarked upon to progress JaC. The ACCESS-CM2 version of CABLE has been ported to JULES 5.3. 
In general changes are made on two fronts to allow CABLE to be run as the Land-Surface Model [LSM]. 
These are changes to the rose-cylc suite and changes to the source code. 
In the first instance we are concerned with running CABLE through JULES standalone [SA] at the single flux site of Point Loobos.

## HaC

The below suite (builds and) runs CABLE through JULES, standalone at Point Loobos.

  **u--bf675@107727**

The suite points to a working copy of the source code which is a checkout from:

https://code.metoffice.gov.uk/svn/jules/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC1@14158


[TRAC link](https://code.metoffice.gov.uk/trac/jules/log/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC1): currently@14232

### On the suite side:

We consider this in two steps. 
First we consider the changes that were implemented to make running CABLE at Loobos possible. 
This follows the work of Danny Eisenberg in implementing Ticket 799 on the JULES, Met Office Science Repository Service [MOSRS].

???

Next we consider the additional [changes](https://code.metoffice.gov.uk/trac/roses-u/changeset?reponame=&new=107727%40b%2Ff%2F6%2F7%2F5&old=105341%40b%2Ff%2F6%2F7%2F5) that were made to this rose-cylc suite to use CABLE-CM2.


### On the code side:

The changes to the code from standard version 5.3 are 
[here.](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=14158%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC1%2Fsrc&old=13068%40main%2Ftrunk%2Fsrc)

A more complete treatment of the differences is [here.](https://trac.nci.org.au/trac/cable/wiki/jhan/ModificationsToJULES)


1.  The CABLE/ code added is equivalent to our code running in ACCESS-CM2 - LESS some changes in the cable_*_main.F90 routines that are the initial contact points with CABLE in both models. 
These changes are mainly to the argument lists. To quickly implement this version we have USEd modules available in SA JULES and neglected to pass everything that was passed in ACCESS-CM2. 

2.  The *_cable.F90 versions of subroutines that are added are copies of the _jls.F90 equivalent with some modifications.
These  modifications are best seen by comparing to the *jls.F90 versions of the files..
NB: Not all the modifications implemented in the ACCESS-CM2 counterparts to these files have been implemented. 
It was considered that whilst these neglected modifications were scientifically necessary, technically they were not.
In the effort to get a working version quickly, the more cumbersome of these were ommitted. 

Considering both 1. and 2. we do not expect this version to be physically correct.
The intent is mainly to have a version against which to compare official JaC submissions.

## Broadly speaking

We want to run CABLE as the LSM in JULES.  
We want a run-time optional switch to select either CABLE or JULES. 
Actually this isn't completely achievable right now as CABLE and JULES have different PFT and soil layer configurations, and in order to be completely switchable not only would both versions of ancillary files and namelists need to be available at the suite level, but also all of the checking mechanisms would have to be modified to allow both configurations to be present.

In the first instance then we want to at least provide a CABLE specific suite.
We want to use the JULES I/O to read the ancillary files and namelists, and also the forcing, and then call CABLE to evaluate Land-Surface processes.
The output going back through JULES I/O.

In this sense whether we run CABLE using CABLE offline (CABLE-CABLE) or through JULES (CABLE-JULES) we should get the same result.

It is almost expected that, in the first instance, this result will be ....erroneous.   

[Further discussion](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/InitializationProblem) of the "initialization" problem.


*******[JaC_Redux Plan](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_ReduxPlan)*******


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/)

