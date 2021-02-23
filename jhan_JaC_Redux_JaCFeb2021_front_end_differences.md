# JULES-5.9 (WITH CABLE)

The files that are added/changed here represent files that exist in the coupled/ directory in CABLE-3.
The params/ directory is common to offline CABLE and JAC.
The coupled/util/ directory in CABLE-3 finds its way to both the util/cable and control/cable/util directories in  JAC, depending on how it is used within JAC, i.e. per tilmestep or at IO.

## View Changes in JAC implementation onto of trunk@5.9+ 

## Per directory:
There are 3 brand new files here ONLY. These are too declare prognostics, declare and arrange reading of nameless to get CABLE surface types and to set some model grid constants for CABLE which can eventually be upgraded to namelist status.

1. [io/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=19325%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJAC-5.9_draft3_MOSRS%2Fsrc%2Fio&old=19297%40main%2Ftrunk%2Fsrc%2Fio)






At the initialisation stage some of the parameters/constants defined here are needed, however we have added the whole directory here in the aim of maximizing this submission. There are two files moved to a params/cable/ specific directory. "cable_types" in particular requires revision later on as this is not entirely appropriate.

2. [params/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=19318%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJAC-5.9_draft3_MOSRS%2Fsrc%2Fparams&old=19138%40main%2Ftrunk%2Fsrc%2Fparams)




There are 3 brand new files here AND cable_pack...() moved to control/cable/util/ as it is used per tilmestep in the interface between JULES and CABLE. "cable_common" requires review at a later date. "cable_runtime_opts" declares and defines values which were other wise defined through cable.nml. This requires elevating to namelist status at a later date.Placement of cal_masks within the directory structure at this present time represents a static definition of the masks, however this has evolved to being called per tilmestep during testing. This needs to be reviewed at a later date.  

3. [util/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=19322%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJAC-5.9_draft3_MOSRS%2Fsrc%2Futil&old=19138%40main%2Ftrunk%2Fsrc%2Futil)



In general we avoided including the changes in here that are necessary to fully couple CABLE, in an effort to seperate the changes needed to the front end."cable_prognostic_info mod" and "cable_surface_types" have been migrated to io/cable/. "cable_pack_mod" has been moved from util/.  The required directory structure has been added without being populated. The ONLY file that is added AND is needed in the initialisation stage is cal_activeTile_mask" to determine CABLE's vector length, "mp".

4. [control/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=19327%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJAC-5.9_draft3_MOSRS%2Fsrc%2Fcontrol&old=19311%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJAC-5.9_draft3_MOSRS%2Fsrc%2Fcontrol)




This is where A LOT of work is done. 


5. [initialisation/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=19327%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJAC-5.9_draft3_MOSRS%2Fsrc%2Finitialisation&old=19297%40main%2Ftrunk%2Fsrc%2Finitialisation)





#### control/
```
5. Translate changes in update_mod* Probably just an IF/THEN/ELSE block


5. Translate/migrate changes in control.F90 - some things need to be across surf_couple_*. Others don't and we can USE them at that level.
```

### 2. initialisation/

This is where a lot of work is Go through this above link ([Total raw diffs:](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannysRawDiffs)
).


Many of these can be stitched together I hope. Jhan will start looking at these now. Danny if you could let me know when you are free to help - this is the area that you are immediately familiar with. 


## Plan

So - postulating that JULES-5.7 will look like what I have described: - following the directries 1. to 7. 

`1. and 6. are fine.`

`7. is more or less fine.`

` 3. and 4. is just a replacement that should be easy to make in JULES-6.0`

`2. and 5. needs some work - 5. being fairly straightforward`


Once we get clarification from Richard we'll know better how far off the mark we are BUT for now I strongly suggest we aim to "ignore" the closed release and aim to get CABLE into a "5.8 submission". This won't be exactly the case as we will be faced with a "6.1 submission" - however - coupled with the "known unknown" is the "known known" and that is that below surf_couple* arg lists are changing and pointers to type members. I don't think any of this changes the outlined work above needing to be done. I also suggest we ignore every other potential application of CABLE in JULES and focus on getting it into MOSRS as a Loobos only LSM. Potentially there will be modifications necessary just to get it working on a single site with a different tile structure. But this will be a simple submission on top of an already existing Loobos model.

I think we should aim for this "5.8 submission" and then massage that into a "6.1 submission".



[Next](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys2)

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/)
