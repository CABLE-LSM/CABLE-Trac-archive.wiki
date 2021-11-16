## CABLE parameters and state vars

CABLE requires different information to that which is available in JULES. These are:

1. tiled soil and snow prognostics (aka prognostics variables)
2. some vegetation and soil type parameters (aka parameters)
3. some variables that are required to be kept between pathways and timesteps (aka state variables)

Consistent with NGMS, and following JULES methodology in this vein,  we construct *3 TYPEs containing the above variables. In a subsequent submission we aim to pick up these TYPEs at the top-level and pass them down to the surf_couple_layer.

The prognostics were finalized and are part of the released JULES6.2.  The only change to this code is the renaming of a scalar dimension.  The "parameters" were partially implemented and part of the released version as far back as JULES5.7. We revise the parameters implementation and initialize the fields to be passed to CABLE. We implement a state variables TYPE here.

The branch is at:

[TRAC](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/vn6.2_parameters_4)

[svn](https://code.metoffice.gov.uk/svn/jules/main/branches/dev/jhansrbinovsky/vn6.2_parameters_4)


There are 11 revisions from the trunk. Below are relevant subsets of those 11 revisions (presented in the format of from:to) and links to the changesets: 

Changesets: [1:7](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21618%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21512%40main%2Ftrunk) simply rename and move files around not change any code. Except for allocate_cable_arrays, which could've been removed in its former state however now mirrors the functionality of its counterpart, allocate_jules_arrays.

Changesets: [7:9](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21620%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21618%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4) implement the declaration/alloc/assign of parameters and state variables, following prognostics and the way JULES does it. Cable_fields_mod is updated to make these new fields available.

Changes in [9:10](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21621%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21620%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4) are trivial renaming of the array dimension.

Changesets: [10:11](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21622%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21621%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4) contain the actual implementation of initializing parameters  and allocating  the "dangling" state vars.











