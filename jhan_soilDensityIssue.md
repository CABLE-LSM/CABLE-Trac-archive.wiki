Hi,

The soil parameters in CABLE are soil%*.  These CAN be set from soilin%* which are read from a namelist (equivalent to def_soil_params.txt). However we get most of the soil params from JULES (or UM) and "pack" them. For a reason which I cant recall Eva wanted to use soilin%* values for ICE instead of those coming through JULES. So we isolate the ICE points and overwrite the soil params there. How - we assume that the soil type is medium clay (2) everywhere except for points where the "surface_type" = ICE (17) and then we set soil properties to ICE (9). 

However, the lingering issue is that  there are  2 parameters that we do not pack from JULES.

We fill these with soilin* = medium clay values. The two parameters are soil%css and soil%rhosoil, the heat capacity and the soil density respectively.  In JULES the heat capacity is stored in hcap_soilt (a  better name I think - heat_capacity would probably be better) but for some reason we have never passed it. JULES does not have a soil density parameter. 

In cable_def_types.F90:
     css,     & ! soil specific heat capacity [kJ/kg/K]
     rhosoil, & ! soil density [kg/m3]
In def_soil_params.txt:
     css ~ O(3)
     rhosoil ~O(3)
In JULES: 
     hcap ~ O(6) [J/K/m^3]

css*rhosoil = O(6) ~~~ hcap from JULES. 
I think the units given for css are wrong. it shoud read [J/kg/K] - NOT kiloJoules. The only time rhosoil is used in the code seems to be to convert css.

We could fix the soilin values and modify the code to eliminate the soil density if there is no other need for it? Or possibly simplest I just leave it 
and on the UM side grab their heat capacity and clobber rhosoil to be =1

Preferences?

Cheers,
Jhan
