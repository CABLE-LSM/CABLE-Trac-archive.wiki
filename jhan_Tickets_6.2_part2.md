## Thread CABLE vars through to surf_couple* layer

CABLE requires different information to that which is available in JULES. These are:

1. tiled soil and snow prognostics (aka prognostics variables)
2. some vegetation and soil type parameters (aka parameters)
3. some variables that are required to be kept between pathways and timesteps (aka working variables)

Consistent with NGMS, and following JULES methodology in this vein,  we construct *3 TYPEs containing the above variables. In a subsequent submission we aim to pick up two of these TYPEs at the top-level (prognostics and working) and pass them down to the surf_couple_layer. We assume that the parameters TYPE can be USEd at the surf_couple_* layer as the members of this TYPE are constant in time (albeit of vector length 17[corresponding to the number of PFTs used in CABLE]). 

The prognostics were finalized and are part of the released JULES6.2.  The only change to this code is the renaming of a scalar dimension(changeset linked below).  The "parameters" were partially implemented and part of the released version as far back as JULES5.7. We revise the parameters implementation to be passed to CABLE as a single TYPE. We implement a working variables TYPE here, which remains effectively empty for the time being. Subsequently we will pass this type to CABLE, and proceeded to add variables to it once have included the functioning CABLE model.

The branch is at:

[TRAC](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/vn6.2_parameters_Penultimate)

[svn](https://code.metoffice.gov.uk/svn/jules/main/branches/dev/jhansrbinovsky/vn6.2_parameters_Penultimate)


There are 9 revisions from the trunk. Below are changesets covering those 9 revisions and brief descriptions: 
