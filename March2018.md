# CABLE committee meeting Minutes, March, 2018

1. Address Action Items From last meeting
  * BP to express his concerns more fully (15 minutes)
     - Concerns raised by BP that protocol was not followed in proceeding with large update to trunk  
     - BP is not working with Rose-Cylc anymore and CABLE-JULES standalone project 
     - **(*ACTION ITEM*)**User guide will be updated to specify that the tagged version must be checked-out to correspond with CABLE-AUX.
     - If a Ticket is assigned to a user then that user will be notified.

  * run_compare.sh script: Martin to tidy and put on Wiki
     - still in progress

  * Update progress on script for single site testing with biogeochemistry and structural dynamics
     - still in progress

  * Moving from interim trunk to trunk: agree on suggestion to move CMIP6-MOSRS to Trunk immediately?
     - we can commit each revision from the interim-trunk to the trunk specifically so that a particular revision can be tested 
       and/or reverted - no urgency

  * Martin to set up gotcha page, suggest lower umin (0.1-0.5) may be more appropriate for offline.
     - ran out of time to discuss

  * #173 casa-restart file names: YPW to look at the ticket.
      - **(*ACTION ITEM*)**proceed with ticket

  * Revisit availability of default restart files
     - ran out of time to discuss

  * CABLEdevelopment.pdf as a google doc https://docs.google.com/presentation/d/1S-sxYkTQ7BZjbYnmq1szPlf21c3J4syX3A1_SKhqhtw/edit?usp=sharing 
     - ran out of time to discuss

  * Time and place for CABLE science meeting?
      - August flagged

2. New tickets to be resolved
     - ran out of time to discuss BUT update follows:
   
   NOT URGENT
   
   * #174 inconsistencies in initialization of wbice
   * #175 %cansto time stepping out of cable_canopy - NOT URGENT

   ALREADY DONE AND IN INTERIM-CMIP6-TRUNK
   * #176 Bug in heat capacity equation and soil density and soil thermal conductivity
   * #183 add variable to prognostic bank AND restrict CASA call too cyclenumber = 2 ONLY
   * #193 Include additional data for gw_model
   * #194 Additional IO needed for reproducibility in ACCESS2.0

3. Date for next meeting

20TH April

4. Other Business

     - - **(*ACTION ITEM*)**Raised by MD coding standards document for JULES inclusion. circulate this document and also script that checks it
