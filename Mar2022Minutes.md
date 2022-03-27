date/time - 1st March 2022, 3-4pm
attendees - IH, CC, RL, YP, Ramzi.
 
order of business:
welcome Ramzi to the CABLE committee
Tickets
[several] Tickets were incorporated into the TRUNK and closed since last meeting
new bug:  YP reported that offline CABLE3 will fail if >10 tiles are present.  An urgent fix has been applied to the TRUNK.
 
Benchmarking - substantial progress has been made including
single site testing up to the point of intersecting with modelevaluation.org is working.  The community does need to define more use cases (configurations) to assist with failure identification.
a prototype for the benchmarking of spatial runs exists but needs checking and connecting to automated plotting and metric evaluation.  This is based on the existing CABLE-WRF benchmarking so some work is necessary to modify the input scripts to accommodate offline CABLE output.
a offline CABLE driver script has been written for use within the Payu suite management software.  It is anticipated that this can be incorporated into CABLE’s ancillary code to facilitate benchmarking and the management of supported configurations.
 
JAC - v6.3 of JULES has just been released.  This includes additional elements of CABLE.  Non-trivial obstacles were encountered during this most recent release cycle.  (not actually discussed but included here for the record).
 
Implementation plan - for multiple reasons it would be beneficial for the community to consider and document the steps required to move the CABLE community (back) onto a common code base.  This (ideally) needs to be undertaken for each major use case and can then be used to prioritise activities. 
 
Major use case identified were (there maybe others)
ESM1.5+CABLE3 (+LUC)
CM2+CABLEx
CABLE3 offline (with/without CASA-CNP, single site and spatial runs)
CABLE-WRF
JAC
ESM3/CM3 + CABLE3 + LUC
 
Known lines of development that need to be considered include (there maybe others)
new land-use change
ground water (ClEx)
Canberra team developments (BLAZE, POP etc.)
 
Consideration should also be given to tagging specific configurations as well as code bases, the intersection with the benchmarking and the role of the NRI in facilitating the plan.
 
Documentation of previous efforts in the general area of ‘implementation’ can be found at  https://docs.google.com/document/d/1sxHZ8w0tqhlXs0Uby61MJGs6lAsYOtmlCNn8gzU5W9c/edit?usp=sharing
 
