## Effective Surface Reflectance

Return Effective Surface Reflectance variables from CABLE. Formerly these were called rad%reffbm AND rad%reffdf

Negelecting certain constants and mask required:


**EffSurfRefl_dif** = F(
[Canopy Reflectance](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhodf), 
[Snow Modified Albedo](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[Canopy Transmitance](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkdm) 
)

**EffSurfRefl_beam** = F(
[Canopy Reflectance](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhobm), 
[Snow Modified Albedo](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[Canopy Transmitance](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkbm) 
)


In terms of formerly named variables:

*EffSurfRefl_dif* 

rad%reffdf = F(
[rad%rhocdf](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhodf), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkdm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkdm) 
)

*EffSurfRefl_beam*

 
rad%reffbm = F(
[rad%rhocbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhobm), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkbm) 
)


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/alb_surft)
