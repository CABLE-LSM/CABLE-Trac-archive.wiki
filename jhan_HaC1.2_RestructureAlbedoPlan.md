## Effective Surface Reflectance

Return Effective Surface Reflectance variables from CABLE. Formerly these were called rad%reffbm AND rad%reffdf

Negelecting certain constants and mask required:


**EffSurfRefl_dif** = F(
[[Canopy Reflectance|jhan_radrhodf]], 
[[Snow Modified Albedo|jhan_ssnowablsoil_sn]], 
[[Canopy Transmitance|jhan_radcexpkdm]] 
)

**EffSurfRefl_beam** = F(
[[Canopy Reflectance|jhan_radrhobm]], 
[[Snow Modified Albedo|jhan_ssnowablsoil_sn]], 
[[Canopy Transmitance|jhan_radcexpkbm]] 
)


In terms of formerly named variables:

*EffSurfRefl_dif* 

rad%reffdf = F(
[[rad%rhocdf|jhan_radrhodf]], 
[[ssnow%albsoilsn|jhan_ssnowablsoil_sn]], 
[[rad%cexpkdm|jhan_radcexpkdm]] 
)

*EffSurfRefl_beam*

 
rad%reffbm = F(
[[rad%rhocbm|jhan_radrhobm]], 
[[ssnow%albsoilsn|jhan_ssnowablsoil_sn]], 
[[rad%cexpkbm|jhan_radcexpkbm]] 
)


[[Previous|jhan_alb_surft]]
