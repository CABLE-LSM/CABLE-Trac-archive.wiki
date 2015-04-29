# CABLE News

This is the most recent monthly message sent to the CABLE email list. To see older messages, [subscribe to the CABLE email list](https://lists.csiro.au/mailman/listinfo/cable-users) and view the [List archive](https://lists.csiro.au/mailman/private/cable-users/).

## CABLE news: April 2015

### Trunk updates
There have been two significant trunk updates this month.

 1. As foreshadowed in September, the CABLE code has been revised to remove many hard-wired parameters from the code and to move them to the parameter files as described in #2 . The code changes can be seen at ca2e8c25817e2e662bbd411c5e3706f882685bf1 . This version of the code will need new parameter files (for CABLE and CASA-CNP) to run successfully. Examples are available at

https://trac.nci.org.au/trac/cable/browser/branches/Share/CABLE-AUX/core/biogeophys/def_veg_params_Ticket2.txt

and

https://trac.nci.org.au/trac/cable/browser/branches/Share/CABLE-AUX/core/biogeochem/pftlookup_csiro_v16_17tiles_Ticket2.csv 

and you will also need to update filename%veg and casafile%cnpbiome in your cable.nml file to use the correct files.
This change should not alter the output from a CABLE simulation. If you notice any differences, or have any other problems with this change, please report them to cable_help@nf.nci.org.au . 

 2. CABLE is now open source. The code header on all source files has been altered to reflect this change and a copy of the open source license has been put into each directory containing code. While this license allows us to redistribute CABLE freely, the NCI CABLE repository will remain our primary development platform and anyone wanting to do CABLE development will need to register to be part of the CABLE group, with the expectation that they will engage with the CABLE community. An updated registration process will be put on the CABLE wiki soon.


### CABLE science video conference and open source celebration
A CABLE science video conference is planned for Thursday 21st May at 2.30pm. The plan is for an hour of talks, then an afternoon tea to celebrate CABLE becoming open source, with a further half hour of talks if we have enough volunteers. We will endeavor to organize cakes at Aspendale, UNSW and CSIRO Yarralumla. If you would like to give a presentation please let me know, including whether you would like a 10 minute or 20 minute timeslot.

### Publications
Thanks to Ying-Ping who continues to update his publications (including one recently accepted for Science) in Published2015 . Please continue to add your publications, with links if available.



----

[PreviousMonth](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/PreviousMonth)
