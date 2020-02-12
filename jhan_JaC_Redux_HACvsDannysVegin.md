## vegin/veg/ e.g. vegtaul

### In HAC
Broad description of process for using parameters all the way down at CABLE

1. declare
2. allocate
3. define
4. USE from 1 and pass

**1.**
```
initialisation/cable/cable_types_mod.F90:REAL, allocatable  :: VegTaul(:,:)  !PARAMETER leaf transmisivity (veg%taul)
```

**2.**
```
initialisation/shared/allocate_cable_arrays_mod.F90:USE cable_types_mod,      ONLY : VegTaul
initialisation/shared/allocate_cable_arrays_mod.F90:ALLOCATE( VegTaul(mp,nrb),              stat = error )
```

**3.**
```
initialisation/standalone/init_cable_mod.F90:USE cable_types_mod,            ONLY : VegXfang, VegTaul, VegRefl
initialisation/standalone/init_cable_mod.F90:call init_veg_from_vegin_JAC(VegXfang, VegTaul, VegRefl, mp, nrb,   &

initialisation/standalone/params/init_params_mod.F90:SUBROUTINE init_veg_from_vegin_JAC(VegXfang, VegTaul, VegRefl, fmp, fnrb, SurfaceType, VeginXfang, VeginTaul, VeginRefl )

initialisation/standalone/params/init_params_mod.F90:VegTaul(:,1) = PACK( VeginTaul1_lp, L_tile_pts )
initialisation/standalone/params/init_params_mod.F90:VegTaul(:,2) = PACK( VeginTaul2_lp, L_tile_pts )
```

**4. **
```
standalone/control.F90:USE cable_types_mod,      ONLY : vegtaul
```
