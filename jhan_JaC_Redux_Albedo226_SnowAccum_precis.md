Albedo testing 226 vs HAC reveale discrepancy in albedos. 
Mostly resolved however difference led me to find snowdepth spike.

spike first (@dt=462) due to dq going negative. See svn diff to reveal where I have now restricted this to min/max(xxx,0) or something

next @dt=562-3 canopy%precis > 0, allowing it into conditional sect in snow_accum where:

canopy%precis > canopy%through > canopy%wcint

This all has to be cleaned up, but basically here

canopy%wcint


         IF( canopy%precis(i) > 0.0 .AND. ssnow%tgg(i,1) < C%TFRZ ) THEN
 
              ssnow%snowd(i) = MAX(ssnow%snowd(i) + canopy%precis(i), 0.0)

AND canopy%precis > 0 remember.

canopy%precis > 0 in cable_canopy:

  canopy%precis = MAX(0.,canopy%through)

  ! Move excess canopy water to throughfall:    ! %through is /dels in UM app. 
  (unpacked in hyd driver) for STASH output
   canopy%through = canopy%through + canopy%spill

%spill isnt a problem here (=0)

%through:
    ! Define canopy throughfall (100% of precip if temp < 0C, see above):
    canopy%through = met%precip_sn + MIN( met%precip - met%precip_sn ,          &
         MAX( 0.0, met%precip - met%precip_sn - canopy%wcint) )
