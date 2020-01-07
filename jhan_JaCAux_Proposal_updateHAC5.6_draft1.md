## Update Hac5.5 to HaC5.6

Update Share/HaC5.5 with all mods from HaC5.5_September5/.

[Branch from trunk@5.6++ ](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC_5.6_trunk16253). 
This first draft implements CABLE-HAC5.5 on top of 5.6. 
In the first instance we will include 99% of these regardless of how appropriate they are so as to verify working at 5.6.


See [full log here](https://code.metoffice.gov.uk/trac/jules/log/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC_5.6_trunk16253).

[Isolated CABLE added files ](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16278%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253&old=16274%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253)

### To be addressed for submission

Later drafts will further modify the below identified issues:

----------------------------------------------------------------------------------------
**control/**

**[This hardwires latitude for Loobos and MUST be addressed](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16292%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253&old=16291%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253)**

[Included mod from UM8.5](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16291%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253&old=16290%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253) which modifies parametrized air temperature below which precipitation is assumed to be snow.


[Modified timstep model driver.](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16293%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253&old=16292%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253) 
This is analogous to our "cbm" routine. Here we have started declaring or mostly using data to pass. However perhaps it is more pertinent to do this from jules.F90 to maintain scope/longevity of the automatic vars. There is also a fudged call to use CABLE zenith angle which can probably be relaxed.
 
[Modified branching points to CABLE via LSM_id=2](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16290%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253&old=16278%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253)

----------------------------------------------------------------------------------------

**io/**

[These CABLE progs will be coming through JULES IO](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16297%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253&old=16293%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253)

----------------------------------------------------------------------------------------

**initialisation/**

[https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=16298%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253&old=16297%40main%2Fbranches%2Fdev%2Fjhanslimit howmuch of cable is initialised here - reinstate with mods
rbinovsky%2FJaC_Redux%2FHaC_5.6_trunk16253 limit how much of cable is initialised here]. We dont need to initaialize this much of CABLE here in HAC. HOWEVER, reinstate with mods - commensurate with the general idea that we for immediate submission we are aiming to pass cable% types to cable, declared at top level, but allocated later
 

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaCAux_Proposal)
