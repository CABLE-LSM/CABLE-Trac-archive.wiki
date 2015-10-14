# CABLE committee meeting, 15th October 2015, 1.45pm 

 1. Trunk updates:

  a) Updates since last meeting: none

  b) Updates in progress

   i) SLI and POP #18, #61. Note extra tickets #93, #94.
*VH/LN did final clean-up of code and documentation. Ready for Jhan to merge, subject to ACCESS testing with switches off, test with CASA-CNP on, and possible ACCESS test with Haverd2013 on. Attach namelist to ticket. Also update namelist in CABLE-AUX with extra options, and ensure documented in namelist file.*
*JK also proposed writing copy of namelist to output file. Has been ticketed already, #33. #54 and #58 also relevant.*

  c) Medlyn stomatal conductance, #56
*Waiting on final check runs to be conducted e.g. GSWP2 case. One relevant code difference between tag where implemented and current trunk. JS has put this on a switch (gswmin*fwsoil). Since gswmin (always?) zero in Medlyn case, should be no impact and switch can be removed. JK to confirm. VH noted possible interaction with #94, i.e. gswmin*fswoil needed for her case.*

  d) Update still to come #62, #66, #68, #70 - waiting on JS/RL to check whether need switches
*RL and JS to audit tickets to see which can be easily resolved and closed and prioritise other tasks.*

 2. FWSOIL_SWITCH related code issues and general code management
*Ying-Ping Wang joined the meeting to provide some general comments on code management e.g. need for model testing/science benchmarking suite and possibility of making use of iLamb, need to have clearer planning of code development priorities (given changes since roadmap), need for communication (email) and documenting changes. Noted limited resources for technical development e.g. pre/post processing of model input/output.*
*Committee largely in agreement with these comments, many have been ongoing discussions at committee meetings and will continue to work through issues as time allows.*
*Specific FWSOIL_SWITCH related code issues: CABLE currently gives poor results for the partitioning between transpiration and soil evaporation. Some work done in the past has not been put onto the trunk - need for all trunk update requests to be ticketed with documentation. BP now working with YPW on a solution (#95).*
*Committee recommends dropping non-linear extrapolation option (since not being used by anyone), fixing typo in Lau and Katul flag name. Also note that coupling of transpiration and photosynthesis should be incorporated as in Haverd2013 option. Merging/rationalisation of FWSOIL options can proceed once relevant code has been added (on switches).*

 3. CABLE land use strategy

 4. CABLE-JULES coupling

  a) Progress with coupling into UM8.5 for ACCESS-CM2. 

  b) CABLE in JULES4.2/UM10.1   

  c) Offline CABLE via JULES - GSWP2 case?

 5.	CABLE  wiki pages - only minor changes

  a) Progress on Beginners guide to CABLE development, [BeginnersGuide](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/BeginnersGuide) - anyone targeted to contribute?

 6.	Benchmarking/test suite

  a)	CABLE technical test suite – other test users?, document on wiki? CASA-CNP test?

  b)	PALS

 7. Technical support

 a) Possible role for Ned - follow-up?

 8. Upcoming meetings

 a) CAWCR workshop (October, Melbourne)

 b) Greenhouse2015 (October, Hobart)

 c) LandMIP meeting (October, Zurich)

 d) OzeWex (December, Gold Coast)

 e) AMOS (special session, land/CABLE, February, Melbourne)

 9.	Next meeting date:  Thursday 12 November, 2pm (or 3rd December)

10.	Any other business


