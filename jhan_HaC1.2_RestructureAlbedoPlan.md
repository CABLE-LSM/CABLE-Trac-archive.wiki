## Re-structure albedo calc

Make the changes that will be tested down explicit path but are necessary for radiation path; i.e.

**return rad%reffbm AND rad%reffdf**

shown here is "a" required variable, x, described as a function F() of the other variables. 

https://trac.nci.org.au/trac/cable/wiki/jhan/


  rad%reffdf = F(
[rad%rhocdf](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhodf), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkdm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkdm) 
)

  rad%reffbm = F(
[rad%rhocbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radrhobm), 
[ssnow%albsoilsn](https://trac.nci.org.au/trac/cable/wiki/jhan/ssnowablsoil_sn), 
[rad%cexpkbm](https://trac.nci.org.au/trac/cable/wiki/jhan/radcexpkbm) 
)


  !H! rad%rhocdf cable_init_radiation()
    !rhoch,  C%GAUSS_W, xk, rad%extkd
    !H!xk
      !xk = SPREAD(xphi1, 2, 3) / SPREAD(cos3, 1, mp) + SPREAD(xphi2, 2, 3)
        !xphi1
          !xphi1 = 0.5 - veg%xfang * (0.633 + 0.33 * veg%xfang)
        !xphi2
          !xphi2 = 0.877 * (1.0 - 2.0 * xphi1)
        !cos3
          !cos3 = COS(C%PI180 * (/ 15.0, 45.0, 75.0 /))

    !H!rad%exkd
      !fn(C%GAUSS_W, xk, xvlai2, canopy%vlaiw)
      !xvlai2 = SPREAD(canopy%vlaiw, 2, 3)

  !H! ssnow%albsoilsn - cbl_snow_albedo
    !H!fn( soil%albsoilf,  sfact )
    !both of these come from IN soil%
      !fn(soil%albsoil1) bare soil albedo - we already have this PACKed
      ! lakes: hard-wired number to be removed in future
      !WHERE( veg%iveg =# 16 ) soil%albsoilf fn( met%tk ) 

    !ssnow%albsoilsn = fn( aliro, snrat, alir)
      !aliro = 0.70      ! albedo for near-infr. on a new snow
        !snrat = fn(snr)
        !snr = ssnow%snowd / max (ssnow%ssdnn, 200.)

    !ssnow%albsoilsn = fn( alvo, snrat, alv)
      !alvo  = 0.95,  &  ! albedo for vis. on a new snow


      !alv = .4 * fzenm * (1. - tmp) + tmp
          !fage = fn( ssnow%snage ) 
          !tmp = fn( met%coszen )
          !fzenm =fn( tmp) 


  !H! rad%cexpkdm - cbl_surface_albedo
      !H!rad%extkdm  
        !H!rad%extkd
        !H!c1 - rhoch()
          !H! CALL calc_rhoch( veg, c1, rhoch )
          !H! veg%taul  veg%refl
      !!canopyvlaiw can pass this in




