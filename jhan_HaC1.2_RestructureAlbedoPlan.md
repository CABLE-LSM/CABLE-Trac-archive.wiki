## Re-structure albedo calc

Make the changes that will be tested down explicit path but are necessary for radiation path; i.e.

**return rad%reffbm AND rad%reffdf**

shown here is "a" required variable, x, described as a function F() of the other variables. 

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

