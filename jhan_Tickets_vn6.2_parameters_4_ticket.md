## CABLE parameters and state vars

We have been running CABLE via JULES in ACCESS variants since CMIP5, however this implementation might be most kindly described as a hacked implementation.  The aim of the JAC project is to formalize the "coupling" of CABLE into JULES, such that via the "lsm_id" switch, a user can easily toggle between CABLE or JULES. Of course it is not as simple as that, and a corresponding configuration has to also be set up (of which we have an example in the existing loobos_gl4 rose stem test).

At the model/code level the appropriate calling points and interface have been worked out. However, CABLE does require additional/different information to that which is available in JULES. These are tiled soil and snow prognostics, some vegetation and soil type parameters, and some variables that are required to be kept between pathways/timesteps (which we shall refer to as "state" vars).  In summary these are:

	1. Prognostics
	2. Parameters
	3. State variables

The prognostics were finalized and are part of the released JULES6.2. The parameters were partially implemented and part of the released version as far back as JULES5.7. The state variables were never previously implemented in this way. We aim to implement these 3 types of CABLE variables considering the requirements of the NGMS. The prognostics have been included in this light. And follow very closely the mechanism which is used by JULES. We do the same with the remaining parameters and state variables.

In the next submission the plan is to thread these 3 CABLE types of info, as TYPEs (props_cbl, pars_cbl, state_cbl) from the top-level through to the surface_couple* layer.  Subsequent to this we can include the entire working CABLE. This threading of CABLE TYPEs to the surface_couple* layer will require a UM linked ticket as well. 

Specifically then in this submission we prepare these types to the extent that they are ready to be picked up and threaded in a subsequent submission. We revise the parameters implementation to initialize them properly and pass them from the top-level down to CABLE as a TYPE, to be picked up from cable_fields_mod (analagous to jules_fields_mod). We implement a state variables TYPE to facilitate passing them from the top-level down to CABLE, also to be picked up from cable_fields_mod. However, note that the declaration of the CABLE state TYPE is currently empty (containing a dummy as a template). Intended member variables will require some work on our part to identify those which are absolutely required. At present CABLE standalone carries upto 10 times more variables as state variables than are actually required. We are mindful that this is far from an ideal situation and will attempt to improve the situation prior to our next submission.

The branch is at:

[TRAC](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/vn6.2_parameters_4)

[svn](https://code.metoffice.gov.uk/svn/jules/main/branches/dev/jhansrbinovsky/vn6.2_parameters_4)


There are 11 revisions from the trunk. Below are relevant subsets of those 11 revisions (presented in the format of from:to) and links to the changesets: 
Changesets:

[1:7](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21618%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21512%40main%2Ftrunk)

[7:9](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21620%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21618%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4)

[9:10](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21621%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21620%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4)

[10:11](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=21622%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4&old=21621%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2Fvn6.2_parameters_4)
