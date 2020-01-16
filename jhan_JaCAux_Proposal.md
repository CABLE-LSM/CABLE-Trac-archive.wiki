### Proposals: Jhan

This is modified since our meeting to include more detail. 


## Aiming to get CABLE in for JULES-5.8

 * This push will leaves CABLE (lsm_id=2) non-compliant with LFRic - to the point of being unusable in LFRic (for now) but that has pretty much always been the case anyway


**Assumptions:**

 * Ticket #940 at least makes it into JULES-5.7 
 * Martin’s land/sea separation work makes it into JULES-5.7

## Proposal 1: Jhan

Prior to release of JULES-5.7 we need to :-
 
 * merge HAC into 5.6 and working on Gadi (3 working days)
     
         -- [Update HAC](https://trac.nci.org.au/trac/cable/wiki/jhan/JaCAux_Proposal/updateHAC5.6_draft1) to branch off JULES trunk@HEAD(16253 - currently [this is 5.6+])

 * merge Ticket 940 into HAC-5.6 (5 working days)
         -- Yet to be seen BUT I think there are modifications which I have made that will conflict with a straight-forward merge - AND I am sure there are additional requirements in the initialisation/ that have not yet been addressed. Regardless I think this will erquire more intensive collaboration between myself and Danny

 * Clean up HAC as much as possible


 * isolate and migrate vars to top-level scope

------------------------------------------------------------------------------------------------------------

* Clean up HAC as much as possible

* Declare CABLE model types as they exist now (more or less - the types do need to be dramatically cleaned up. Probably halved!!) at highest level in JULES
      
      ```
      * Pass them to CABLE

      * But do not allocate them until we get to CABLE (I've tested this can be done albeit in a dummy model)

      * Probably don't need to this for rad% vegin% etc
      ```


------------------------------------------------------------------------------------------------------------


* From here on CABLE is a work in progress
 
      * Separate canopy/soilsnow

      * Work on these separately

      * etc  etc etc


[Previous](https://trac.nci.org.au/trac/cable/wiki/JACmeetingJan15th2020)
