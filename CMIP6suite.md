## Over-arching ticket for CABLE-CMIP6 development.

**standard suite:  u-ap748**

All source code is extracted from  MOSRS. All source code relevant to CABLE is extracted from Shared branches at specific revisions on MOSRS. (see app/fcm_make_um/rose-app.conf)


**Note:** default run length is set to 3 months in express queue

**Note:** default CASA-CNP is switched on:


Comparisson of walltime for first month: 

icycle=0   Walltime Used: 00:43:09

icycle=3   Walltime Used: 00:59:50

Assuming this is roughly indicative of the relative times required by each model this likley gives us ~20 months per day with CASA on and ~26 months per day with CASA off.



**Note:**Known issues (Ticketed [with ACCESS-CM2 development Tickets](https://accessdev.nci.org.au/trac/wiki/access/ACCESS-CM2/DevelopmentIssues))

[CABLE](https://accessdev.nci.org.au/trac/ticket/335)

[STASHmaster_A](https://accessdev.nci.org.au/trac/ticket/336)

[cable.nml placement](https://accessdev.nci.org.au/trac/ticket/337)

[cable.nml read from top_level](https://accessdev.nci.org.au/trac/ticket/338)




**Note:**Known issues (Ticketed with CABLE)

* #161 - CASA pools are initialized to zero. Soil order = 4.0

* #162 - Soil/snow initializations still to be evaluated (I "think" they are reasonably OK)

* #163 - With CASA-CNP switched on it most land points seem to behaving as expected, however one point on the Norther Coast of Finland/Norway?? has very large values
