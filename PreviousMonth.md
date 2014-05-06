# CABLE News

This is the most recent monthly message sent to the CABLE email list. To see older messages, [subscribe to the CABLE email list](https://lists.csiro.au/mailman/listinfo/cable-users) and view the [List archive](https://lists.csiro.au/mailman/private/cable-users/).

## CABLE news: March 2014

### CABLE publications
Over the last month there have been many additions to the CABLE published papers list (CablePublishedPapers). Thanks and congratulations to Jatin, Annette, Ying-Ping, Mark and Vanessa for adding/updating papers. Please take some time to browse the list for papers that might be of interest to you.

### CABLE trunk updates
A number of code changes have gone into the CABLE trunk this month. See https://trac.nci.org.au/trac/cable/log/trunk for a full list. In particular:
 * For ACCESS applications using CASA-CNP, it was necessary to pass through the day of year from the UM into CABLE. Further details can be found at #45. Note that for ACCESS users, you will need to compile with a branch of ACCESS that has compatible argument lists for passing between UM and CABLE subroutines. An appropriate branch is listed in the #45 information.
 * CASA-CNP has had a number of changes made to try and reduce instances where NPP goes negative and/or the leaf carbon pool goes to zero. These were required for ACCESS-ESM applications. Details are given in #46.
 * A number of small changes that had previously been added to the trunk (mostly described in #30) have now been made switchable. See #48. This was to allow backwards compatibility with some coupled model runs that are being used to develop ACCESS1.4. The switches currently default to false and can be set in the cable namelist, which has been updated to include these in https://trac.nci.org.au/trac/cable/browser/branches/Share/CABLE-AUX/UM. 
 * The header on every file has been changed since the location given for the CABLE license was incorrect.

It is our aim that all future code changes will go into the trunk on switches. If you are currently working on code development, please consider updating your branch against the trunk, or starting a new branch from the current trunk. This is important for consolidating your changes back into the trunk at a future time.

### CABLE video conference
The next CABLE video conference will be on 25th June, 2-4 pm. This will be an opportunity for anyone who wants to present 1-2 slides on current work or planned work with CABLE. The video conference will be coordinated by Jatin Kala (UNSW) and Lauren Stevens (CSIRO) so look out for more information from them nearer the time.

### Next three months
I will be taking long service leave from Apr 7 to July 11. During this time, my CABLE coordination role will be shared amongst other members of the CABLE committee, with Jhan Srbinovsky chairing the committee and Jhan and Gab preparing 'CABLE news'. CABLE related queries should be sent to cable_help@nf.nci.org.au

----

----

Back to [CableNews](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CableNews) 
