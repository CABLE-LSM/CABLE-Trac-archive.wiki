# CABLE committee meeting, 10th December 2015, 2.00pm 

 1. End of year ticket review 
* BP, JS, RL met and reviewed tickets. Some notes added. Milestone updated to reflect whether implementation begun etc. Active tickets by milestone view (https://trac.nci.org.au/trac/cable/report/3) is useful.*

 2. Trunk updates:

  a) Updates in progress

   i) Medlyn stomatal conductance, #56. Minor fixes based on review by BP.
*JS currently has problem with this version crashing at start of ACCESS run. Will commit to trunk when problem identified.*

   ii) #62 (radiation/albedo bug fix, ASAP), #92 (if BP confirms), #66 (initialisation bug), #89
*These relatively simple changes were checked as part of the ticket review and can be bundled together to go into the trunk after #56*

   ii) SLI and POP, #18, #61, #93, #94. Progress on remaining issues from last minutes? Query #90/#91/#73?
*Confirmed that #91 is a duplicate of #90 and can be closed. RL to action. #90 should be already dealt with in the SLI/POP branch and so will be part of the bundle to be included. Need to start testing impact of any of the minor changes (#90, #93, #73) on ACCESS cases (i.e. if switched on). Need to alert BP to #94 work that is I/O related to avoid duplication of effort. In particular, there is useful capability to run a subset of the globe using a global input file.*
 
   iii) #95 (and #44)
*Note related work under Haverd2013 switch (#93). Need to work towards systematic testing to determine best choice of switches for different applications (see below re Ned's possible contribution.*

  b) Update still to come #70 (BP to check backwards-compatibility)


 3. CABLE for CMIP6, [ACCESS-CM2](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/ACCESS-CM2#)
*Video conference held 8/12/15. Discussed timelines (need code coupled reliably by March 2016). Work progressing at UNSW to test bundle of hydrology improvements in ACCESS C20C+ runs.*

 4. Land use change in CABLE, [LandUse](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/LandUse)
*Workshop held 3/12/15. Timelines for implementation into ACCESS for CMIP6 may be challenging. VH proposed initiating some technical discussions early in the new year, and could visit Aspendale if required.*

 5. CABLE-JULES coupling

  a) Progress with coupling into UM8.5 for ACCESS-CM2. 

  b) CABLE in JULES4.2/UM10.1, RL meeting with Martin B
 
 6.	Benchmarking/test suite

  a)	CABLE technical test suite – other test users?, document on wiki? CASA-CNP test?

  b)	PALS

  c) Promotion/use of other bench-marking tools e.g. iLambs, ESMValTool

 7. Technical support

 a) Possible role for Ned - follow-up?

 8. Meetings

 a) LandMIP meeting (October, Zurich), GA to report

 b) OzeWex (December, Gold Coast), report

 c) AMOS (special session, land/CABLE, February, Melbourne)


 9.	Next meeting date:  January or February?

10.	Any other business

