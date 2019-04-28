## Effective Surface Reflectance

Return Effective Surface Reflectance variables from CABLE. Formerly these were called rad%reffbm AND rad%reffdf

Negelecting certain constants and mask required:


**EffSurfRefl_dif** [rad%ruffed] = F(
[rad%rhocdf](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhodf), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkdm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkdm) 
)

**EffSurfRefl_beam** [rad%reffbm] = F(
[rad%rhocbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhobm), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkbm) 
)
