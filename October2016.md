# CABLE committee meeting, 19th October 2016, 2.00pm (AEST) 

 1. Trunk updates:

 a) Updates this month 
   1) See #128
   
   2) logs of updates @ https://trac.nci.org.au/trac/cable/log/trunk?action=stop_on_copy&rev=3825&stop_rev=3824&mode=stop_on_copy&verbose=on
   
   3) A part III of this series of updates will be made this afternoon once corresponding ".trunk_sumbal" files have been generated. However, these are largely obsolete as Jenkins testing is online.
   
   4) ACCESS is at present unusable with the head of the trunk. Ad hoc modifications to the trunk to run in ACCESS can be made. Updating the trunk so that these are not necessary is in progress.
   
   5) As this is such a large update, as well as removing immediate ACCESS capability, I suggest we spam cable_users?
   
   6)  I suggest we spam cable_users re: Jenkins usage once this is finalised.

*Changes include bug fixes and addition of VH modules. Extra changes in progress to ensure backwards-compatibility of I/O. This version should be tagged but would be good to have a solution on ACCESS compiling and running first. Issue is associated with use of netcdf. Need to assess need for any further documentation. *

 b) Updates in progress

   i) GSWP3 #86 - had approved but does this need new merge with trunk?

*Yes*

   ii) #62 (radiation/albedo bug fix, ASAP), #92 (if BP confirms), #66 (initialisation bug), #89 - Jenkins tests? - are any of these included in the trunk update?

*#66 done in this months update. #89 can be closed.*

   iii) SLI and POP and other VH/LN enhancements, #18, #61, #73, #93, #90, #94.  - presumably these all now in, but work still required for ACCESS applications??

*Incorporated under #128 and have gone into trunk.*
 
   iv) #95 (and #44) - ??

*#95 will overlap with Haverd2013 option. Needs to be switchable.*

   v) #70 - ready to go in - ??

*JS to work through remaining tickets on this list and resolve where appropriate with input from BP.*

 2. CABLE community activities

 a) Trunk consolidation/priorities. See notes: [CodeConsolidation](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CodeConsolidation). Next steps (including action items from last meeting)?

*MD hydrology to be next merge, then need to assess BP/YPW branch against trunk and consolidate.*

 b) CABLE video conference, October 26th. Program?

*VH talk, then mostly discussion around bench-marking (YPW and GA to lead), I/O (CC and BP), role of CABLE committee and coordinator (RL).*

 3. Land-surface modelling issues paper (2 pages) for ACCESS roadmap planning meeting

*Brief discussion as input to writing team for issues paper due Nov 14 (RL, HZ or ID and GA). Issue of CABLE pathway for NWP, DA. Draft document to be circulated when written (also to be circulated to ACCESS RLG group around Nov 7).*

 4. CABLE-JULES coupling

 a) Progress with coupling into UM8.5 for ACCESS-CM2. 

 b) CABLE in JULES4.2+/UM10.+ - Video con with Met Office

  5.	Benchmarking/test suite

 a)	CABLE technical test suite – Jenkins work (NH), ACCESS tests

 b)	PALS

 c)     C-cycle addition to test suite: 1000 pts TRENDY experiment?

 6. Meetings

 a) AMOS conference 2017, abstract deadline passed

 7. CABLE committee role, priorities, scope of coordinator's role  (see https://jules.jchmr.org/community/management for JULES management, code management for CLM: https://trello.com/b/yzLcXkAx/cesm-clm-and-rtm-development )

 8.	Next meeting date:  Wednesday November 30th, 2pm?


 9.	Any other business
