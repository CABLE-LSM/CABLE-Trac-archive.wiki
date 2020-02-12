### Summary:

As @ 13/2/2020 (and initially) [Shared branch vn5.7_CABLE](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/Share/vn5.7_CABLE/) is effectively our foreseen trunk@5.7 (i.e. the trunk n ow + Danny's #940 submission)


The development branch [vn5.7_CABLE_mergeHAC1](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/vn5.7_CABLE_mergeHAC1) is vn5.7_CABLE plus elements merged from working HAC-5.7 BUT only up to the point of calling CABLE. i.e. we have left off the working part that calls CABLE and only included the changes therein that affect, are necessary, or removed un-necessary bits from the front-end.

This corresponds mainly to 2., 3. and 4. [here](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys) with one small difference in io/ as well.

** The mods in params/ and util/ **

The [differences](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16766%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn5.7_CABLE_mergeHAC2&old=16725%40main%2Fbranches%2Fdev%2FShare%2Fvn5.7_CABLE)
are generally replacing the existing files with the versions from the fully operational HAC. The directory structure there is generally different but that move is not made here.

** The mods in initalisation/ **

[The mods in initalisation/ before](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16768%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn5.7_CABLE_mergeHAC2&old=16766%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn5.7_CABLE_mergeHAC2) we run int a major obstacle with vegan%

In the HAC version we use CABLE's built in mechanism for attributing these parameters - in general. On the albedo/radiation CALL we use the passed values required ONLY. We have grabbed these from values read at the top level and passed them through surf_couple_radiation(). We will expand

params/init_params_mod.F90:SUBROUTINE init_veg_from_vegin_JAC

from attributing only these few vars required on albedo/radiation CALL to define all of veg%. We have to work out how this is being done at present.

[vegin/veg/e.g vegtaul](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannysVegin)


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys2)
[Next](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys4)

