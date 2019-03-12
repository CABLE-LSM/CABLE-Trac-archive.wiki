#  HaC 

[HaC version 1.0](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.0)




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




[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux)
