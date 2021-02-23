## CABLE in JULES (standalone)

[initialisation flowchart](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/initialisation_flowchart)

[Differences](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/front_end_differences)

 
This is how things happen now. No doubt we can improve upon them down the track. 

Consider this implementation in three stages. 

 1. Chages to the front end
 2. Chages moving through JULES to where CABLE is called
 3. Chages within CABLE - CABLE-3.0

jules.F90
```
PROGRAM jules 
```
**1.** [CALL init](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/initialization)(....,......,                                    &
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
**3.** [ CALL control](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/Timestep_loop)(...,........,.....,)
```
END  DO
```


**1.** [CABLE Differences](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannys)
