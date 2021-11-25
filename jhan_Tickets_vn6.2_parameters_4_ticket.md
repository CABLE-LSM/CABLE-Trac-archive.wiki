## CABLE parameters and state vars

CABLE requires different information to that which is available in JULES. These are:

1. tiled soil and snow prognostics (aka prognostics variables)
2. some vegetation and soil type parameters (aka parameters)
3. some variables that are required to be kept between pathways and timesteps (aka working variables)

Consistent with NGMS, and following JULES methodology in this vein,  we construct *3 TYPEs containing the above variables. In a subsequent submission we aim to pick up two of these TYPEs at the top-level (prognostics and working) and pass them down to the surf_couple_layer. We assume that the parameters TYPE can be USEd at the surf_couple_* layer as the members of this TYPE are constant in time (albeit of vector length 17[corresponding to the number of PFTs used in CABLE]). 

The prognostics were finalized and are part of the released JULES6.2.  The only change to this code is the renaming of a scalar dimension(changeset linked below).  The "parameters" were partially implemented and part of the released version as far back as JULES5.7. We revise the parameters implementation to be passed to CABLE as a single TYPE. We implement a working variables TYPE here, which remains effectively empty for the time being. Subsequently we will pass this type to CABLE, and proceeded to add variables to it once have included the functioning CABLE model.

The branch is at:

[TRAC](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/vn6.2_parameters_Penultimate)

[svn](https://code.metoffice.gov.uk/svn/jules/main/branches/dev/jhansrbinovsky/vn6.2_parameters_Penultimate)


There are 9 revisions from the trunk. Below are relevant subsets of those 9 revisions and links to the changesets: 

[Changeset 1](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21734%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate&old=21733%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate) simply remove redundant files. 

[Changesets 2,3,4](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21737%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate&old=21734%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate) simply rename and move files around not change any code. 


[Changeset 5](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21738%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate&old=21737%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate) Update grid_constants to include constants to be USEd to define dimensions of CABLE arrays. Update progs_cbl to be consistent with these mods to grid_constants

[Changeset 6](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21739%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate&old=21738%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate) Construct parametrs TYPE to be USEd to send to CABLE

[Changeset 7](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21740%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate&old=21739%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate) Construct working TYPE to be USEd/passed to send to CABLE

[Changeset 8](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21741%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate&old=21740%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate) Updated to reflect additional TYPEs made available here

[Changeset 9](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21742%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate&old=21741%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_Penultimate) Finally - mods to JULES files. These changes are updated to be consistent with name changes and files deleted in previos revisions here 












