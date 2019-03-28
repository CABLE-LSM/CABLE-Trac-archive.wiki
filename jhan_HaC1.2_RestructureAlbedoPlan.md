## Re-structure albedo calc

Make the changes that will be tested down explicit path but are necessary for radiation path; i.e.

**return rad%reffbm AND rad%reffdf** - **eff**ective canopy beam and diffuse reflectance



Certain masks require met%fsd and canopy%vlaiw to be known. We had previosly considered the use of the zenith angle in place of fsd - however this does not appear to be viable.


Shown herein is "a" required variable, x, described as a function F() of the other variables. 

**rad%reffdf** = F(
[rad%rhocdf](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhodf), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkdm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkdm) 
)

**rad%reffbm** = F(
[rad%rhocbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhobm), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkbm) 
)

Rename these: EffRefl_beam, EffRefl_dif
