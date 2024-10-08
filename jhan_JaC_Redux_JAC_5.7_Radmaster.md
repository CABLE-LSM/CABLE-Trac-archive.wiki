## Changes in Rad/Albedo pathway

These changes reproduce the trunk as indicated in the extensive testing shown through #224 and #226. NB: There are in general zero changes to the science employed and where there are minor science changes these have been discussed at length. The code has merely been organized, data usage has been much simplified by eliminating types and explicitly only carrying/passing what is actually needed and variable names changed to be meaningful. Further note this has also been verified in offline applications.
 
The code shown herein does not include argument lists or headers. Inline comments are separated into grey-ish boxes. Otherwise this is exactly the same code.

## src/science_cable/radiation

[[cbl_init_radiation.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_init_radiation]]

[[cbl_radiation.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_radiation]]

[[cbl_rhoch.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_rhoch]]

[[cbl_sinbet.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_sinbet]]

[[cbl_spitter.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_spitter]]




## src/science_cable/albedo

[[ cbl_albedo.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_albedo]]

[[ cbl_snow_albedo.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_snow_albedo]]

[[ cbl_soilColour_albedo.F90|jhan_JaC_Redux_JAC-5.7_Radmaster_soilColour_albedo]]




[[Previous|jhan_JaC_Redux_JAC-5.7_p8]]
