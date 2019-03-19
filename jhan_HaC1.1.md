## HaC version 1.1

First we note that [the variables actually required at the radiation call](https://trac.nci.org.au/trac/cable/wiki/JaC_radiation_pathway_1) have been overstated in previous implementations.

  * We first remove these superfluous variables from our calls.  
  * We separate the albedo, radiation subroutines and files into seperate modules so we can exclusively use these on the radiation call. 
  * We remove un-neccessary calls and allocations in the radiation pathway.
  * We separate subroutines to define L_tile_pts much earlier than previously

first working with code 
[@ revision 14310](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/jhansrbinovsky/JaC_Redux/HaC_vn5.4_r14197_2?rev=14310)

[TRAC differences from HaC1.0](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=14310%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC_Redux%2FHaC_vn5.4_r14197_2&old=14246%40main%2Fbranches%2Fdev%2FShare%2FHaC_vn5.4_r14197#file25)


In [HaC version 1.2](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.2) we plan to: 
  
  1. Further tidy this implementation. 
  
And **NOT** alter the results - i.e. maintain bitwise reproducability.


Bitwise reproducability will be compromised in version 1.3.



[added to Share@ 14400](https://code.metoffice.gov.uk/trac/jules/browser/main/branches/dev/Share/HaC_vn5.4_r14197?rev=14400)




[HaC version 1.2](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.2)


[HaC version 1.0](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.0)


[HaC](https://trac.nci.org.au/trac/cable/wiki/jhHaC)
