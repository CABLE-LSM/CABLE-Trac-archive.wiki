## Modifications in src/params/

**i)** Just added [added some constants](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=17001%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Fparams&old=16253%40main%2Ftrunk%2Fsrc%2Fparams).


**ii) cable_types_mod.F90**' [These changes](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=17003%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Fparams&old=17001%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FJAC5.7_draft1%2Fsrc%2Fparams) - Most of this is unnecessary. We will need to migrate most of cable_define_types here, but moved out of params directory. Declaration of soilin/vegin params moved to a file cable_params_mod.

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/p1) | 
[Next](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/p3)
