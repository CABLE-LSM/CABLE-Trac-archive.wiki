Albedo testing 226 vs HAC revealed discrepancy in albedo and associated quantities. 
Mostly resolved however difference led me to find snowdepth spike.

spike first (@dt=462) due to dq going negative. See svn diff to reveal where I have now restricted this to min/max(xxx,0) or something

next @dt=562-3 canopy%precis > 0, allowing it into conditional sect in snow_accum where:


```
IF( canopy%precis(i) > 0.0 .AND. ssnow%tgg(i,1) < C%TFRZ ) THEN
 
 ssnow%snowd(i) = MAX(ssnow%snowd(i) + canopy%precis(i), 0.0)
```

snowd > 0 because %precis > 0
```
canopy%precis > canopy%through (> canopy%wcint)
```

%wcint here may be no problem here but this all has to be cleaned up. Basically here

canopy%precis > 0 defined in cable_canopy:
```
  canopy%precis = MAX(0.,canopy%through)
```

canopy%through > 0 defined in cable_canopy(surface_wetness_factor):

```
  ! Move excess canopy water to throughfall:    ! %through is /dels in UM app. 
  (unpacked in hyd driver) for STASH output
   canopy%through = canopy%through + canopy%spill
```

%spill isnt a problem here (=0), canopy%through > 0 already:

```
    ! Define canopy throughfall (100% of precip if temp < 0C, see above):
    canopy%through = met%precip_sn + MIN( met%precip - met%precip_sn ,          &
         MAX( 0.0, met%precip - met%precip_sn - canopy%wcint) )
```

### Revisit in more detail

But for now implement top down fix, directed by comments:

So %through assumed to be 100% if air temp?? < 0 - 

Where snowd is going +ve it would seem that this is catching situations where precip drizzles through canopy to sub-zero surface and instantly freezes.

```
IF( canopy%precis(i) > 0.0 .AND. ssnow%tgg(i,1) < C%TFRZ ) THEN
 
 ssnow%snowd(i) = MAX(ssnow%snowd(i) + canopy%precis(i), 0.0)
```

 My own experience in snow suggests that whilst this might be true for VERY cold ground with a little bit of water, it generally isnt. Its more like:

```
IF( canopy%precis(i) > 0.0 .AND. ssnow%tgg(i,1) < C%TFRZ ) THEN
 IF IT IS VERY COLD GROUND AND canopy%precis < tHIS AMOUNT IS TOTALLY ARBITRary ATM 
   ssnow%snowd(i) = MAX(ssnow%snowd(i) + canopy%precis(i), 0.0)
```


this is reasonable BUT restrict change to snow depth IF and only if there is actually snow as well

[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/Albedo226)
