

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




