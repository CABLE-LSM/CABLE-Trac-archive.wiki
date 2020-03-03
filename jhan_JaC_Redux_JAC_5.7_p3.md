## src/initialisation

**shared/allocate_cable_arrays**

[These changes](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=17006%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Finitialisation&old=16935%40main%2Ftrunk%2Fsrc%2Finitialisation) include updating the data USEd through modules. USEing the new cable_params_mod inplace of cable_types_mod. Allocating the leaf angle member of the veg% type (Xfang). 


**ancillaries/init_ancillaries.inc**

[call allocate_cable_progs elewhere](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=17007%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Finitialisation%2Fstandalone%2Fancillaries&old=16935%40main%2Ftrunk%2Fsrc%2Finitialisation%2Fstandalone%2Fancillaries).

**grid/init_model_grid.inc**

[CALL allocate_cable_progs](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=17008%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Finitialisation%2Fstandalone%2Fgrid&old=16891%40main%2Ftrunk%2Fsrc%2Finitialisation%2Fstandalone%2Fgrid) from here. Later can CALL allocate_cable_arrays from here as well.
 
** params/init_pftparm.inc**

[Remove duplicate dec of vegin](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=17009%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Finitialisation%2Fstandalone%2Fparams&old=16935%40main%2Ftrunk%2Fsrc%2Finitialisation%2Fstandalone%2Fparams)

**init_cable_mod.F90**

[allocate L_tile_pts here instead and initialize veg TYPE](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=17010%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Finitialisation%2Fstandalone&old=17009%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Finitialisation%2Fstandalone) (this is veg type needed on rad pathway only need to do them all, and soil%)

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/p2) | 
[Next](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/p4)
