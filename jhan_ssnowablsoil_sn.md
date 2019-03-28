## ssnow%albsoilsn

  * is currently being evaluated in cbl_snow_albedo()

**snow%albsoilsn is first initialized as:**

snow%albsoilsn = F( 
[soil%albsoilf](https://trac.nci.org.au/trac/cable/wiki/jhan/soilalbsoil),  sfact )

 both of these come from IN soil%
 

**snow%albsoilsn is updated as:**

ssnow%albsoilsn = F( aliro, snrat, alir, , snow%albsoilsn )
      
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

This is remarkable. What appears to be the Total albedo as seen by incoming radiation uses a soil albedo modified for snow! but what about there being n snow at all. despite the dozen variables and "numbers" here which are not referenced at all.     


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC1.2/RestructureAlbedoPlan)

