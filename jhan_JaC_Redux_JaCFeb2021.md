## CABLE in JULES (standalone)

[initialisation_flowchart initialisation flowchart](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/)
 
This is how things happen now. No doubt we can improve upon them down the track.
 
jules.F90
```
PROGRAM jules 
```
[CALL init](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/initialization)(....,......,                                    &
                 , ainfo_data,                            &
                   ...,...)
```
!-----------------------------------------------------------------------------
! Loop over timesteps.
! Note that the number of timesteps is of unknown length at the start of run,
! if the model is to determine when it has spun up.
!-----------------------------------------------------------------------------
DO    !  timestep
  !-----------------------------------------------------------------------------
  ! Call the main model science routine
  !-----------------------------------------------------------------------------
```
[ CALL control](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/Timestep_loop)(...,........,.....,)
```
END  DO
```
