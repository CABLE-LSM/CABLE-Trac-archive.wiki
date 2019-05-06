## cbl_init_radiation.90

Subroutine init_radiation(...)

...
...

! Compute common scaling co-efficients used throughout init_radiation
```
call Common_InitRad_Scalings(...)
```

! Define Raw extinction co-efficients for direct beam/diffuse radiation

! Largely parametrized per PFT. Does depend on zenith angle and effective LAI 

! [Formerly rad%extkb, rad%extkd]  
```
call ExtinctionCoeff(...) 
```

! Define effective Extinction co-efficient for direct beam/diffuse radiation

! Raw Extincion Co-eff modified by parametrized leaf reflect(transmit)ance

! [Formerly rad%extkbm, rad%extkdm ]
```
call EffectiveExtinctCoeffs(...)
```
 
! Offline/standalone forcing gives us total downward Shortwave. We have

! previosuly, arbitratily split this into NIR/VIS (50/50). We use 

!Spitter function to split these bands into direct beam and diffuse components
```
IF( jls_standalone .AND. .NOT. jls_radiation )  &
  CALL BeamFraction(...) 
```

End subroutine
