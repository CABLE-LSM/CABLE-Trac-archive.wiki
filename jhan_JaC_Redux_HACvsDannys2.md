# vn5.7_CABLE

The previous comparison branches assumed that the truk@HEAD from approx. one month ago was still the same. 
Unfortunately it is not.
Unfortunately there are significant differences (hundreds).

The [Shared branch](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/Share/vn5.7_CABLE/) merges the trunk @ 16685 (8th February 2020) 

Includes Danny's ticket 940 AND HaC.

A branch was made from here to begin implementation of the Plan outlined on the 
[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys) page. 

The major work will be to the initialisation/ branch. A large part of this will entail stitching together what is already available using the Quasi-trunk and what has been HaCked together to make CABLE work. We decided before we began to make sure we could go all the way and make CABLE-HAC work.

Some modifications to the [Shared branch](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/Share/vn5.7_CABLE/) were required.


This [working branch](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/vn5.7_CABLE_mergeHAC1?rev=16744) has not been fully tested.

 
The next step is to somewhat backtrack and add/modify to [Shared branch](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/Share/vn5.7_CABLE/) the "married" changes.

### Danny
1. verify [Shared branch](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/Share/vn5.7_CABLE) @16723 works with Danny's rose-stem test, lsm_id =1
2. verify [Shared branch](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/Share/vn5.7_CABLE/) + [married changes](https://code.metoffice.gov.uk/trac/jules/log/main/branches/dev/jhansrbinovsky/JaC-5.7/vn5.7_CABLE_mergeHAC4) works with Danny's rose-stem test, lsm_id =1

[Comparison plots](https://accessdev.nci.org.au/p66/jxs599/HaC/HaC5.7_HaC4/) of 
[Married changes](https://code.metoffice.gov.uk/trac/jules/log/main/branches/dev/jhansrbinovsky/JaC-5.7/vn5.7_CABLE_mergeHAC4) branch compared to HAC versions to date @ Loobos (with CABLE's calculation of zenith angle in place (for the sake of CABLE-HAC vs CABLE-CABLE comparison)

[Next](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys3)
[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys)
