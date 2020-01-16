**Assumptions:**

 * Ticket #940 at least makes it into JULES-5.7 
 * Martin’s land/sea separation work makes it into JULES-5.7


## Proposal 1: Jhan

* Push to incorporate CABLE in last vn5 AND next release

* Leaves CABLE (ism_id=2) non-compliant with LFRic - to the point of being unusable in LFRic (for now)

------------------------------------------------------------------------------------------------------------

* Clean up HAC as much as possible

* [Update HAC](https://trac.nci.org.au/trac/cable/wiki/jhan/JaCAux_Proposal/updateHAC5.6_draft1) to branch off JULES trunk@HEAD(16253 - currently [this is 5.6+])

* Submit Danny's ticket separately and let UMST merge new HAC ticket(maybe?)

* Declare CABLE model types as they exist now at highest level in JULES
      
      ```
      * Pass them to CABLE

      * But do not allocate them until we get to CABLE (I've tested this can be done albeit in a dummy model)

      * Probably don't need to this for rad% vegin% etc
      ```

* From here on CABLE is a work in progress
 
      * Separate canopy/soilsnow

      * Work on these separately

      * etc  etc etc


[Previous](https://trac.nci.org.au/trac/cable/wiki/JACmeetingJan15th2020)
