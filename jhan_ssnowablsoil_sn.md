## ssnow%albsoilsn

  * is currently being evaluated in cbl_snow_albedo()

snow%albsoilsn is first initialized as:

snow%albsoilsn = F( soil%albsoilf,  sfact )

 both of these come from IN soil%


soil%albsoilf =F(soil%albsoil) 

where soil%albsoil comes from bare soil albedo - we already have this PACKed

However,it is more complicated on "lake" tiles where 
 
soil%albsoilf = F( met%tk ) 

snow%albsoilsn is updated as:

ssnow%albsoilsn = F( aliro, snrat, alir)
      
where aliro = 0.70      ! albedo for near-infr. on a new snow
      snrat = F(snr)
      snr = F( ssnow%snowd, ssnow%ssdnn )

where ssnow%snowd, ssnow%ssdnn have been PACKed, even on rad call. 

Alternatively;

ssnow%albsoilsn = F( alvo, snrat, alv)

where alvo  = 0.95,  &  ! albedo for vis. on a new snow
      alv = F( fzenm, tmp )
          fzenm = F( tmp, met%coszen ) 
             
          tmp = F (fage)
                    
             fage = F( ssnow%snage ) 

where ssnow%snage has been PACKed, even on rad call. 
where met%coszen will if it hasnt alrready be packed - even on the RAD call       

  !H! rad%cexpkdm - cbl_surface_albedo
      !H!rad%extkdm  
        !H!rad%extkd
        !H!c1 - rhoch()
          !H! CALL calc_rhoch( veg, c1, rhoch )
          !H! veg%taul  veg%refl
      !!canopyvlaiw can pass this in




