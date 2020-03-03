## Changes in Rad/Albedo pathway

These changes reproduce the trunk as indicated in the extensive testing shown through #224 and #226. NB: There are in general zero changes to the science employed and where there are minor science changes these have been discussed at length. The code has merely been organized, data usage has been much simplified by eliminating types and explicitly only carrying/passing what is actually needed and variable names changed to be meaningful. Further note this has also been verified in offline applications.
 
The code shown herein does not include argument lists or headers. Inline comments are separated into grey-ish boxes. Otherwise this is exactly the same code.

## src/science_cable/radiation

[cbl_init_radiation.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/init_radiation)

[cbl_radiation.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/radiation)

[cbl_rhoch.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/rhoch)

[cbl_sinbet.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/sinbet)

[cbl_spitter.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/spitter)




## src/science_cable/albedo

[ cbl_albedo.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/albedo)

[ cbl_snow_albedo.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/snow_albedo)

[ cbl_soilColour_albedo.F90](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/Radmaster/soilColour_albedo)




[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JAC-5.7/p8)
