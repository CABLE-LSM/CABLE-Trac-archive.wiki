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

### In 940

** 1 .**
Curiously done twice:
```
params/shared/cable_types_mod.F90:TYPE vegin_type - This one remains zero
initialisation/standalone/params/init_pftparm.inc:TYPE vegin_type
```

** 2. **
```
initialisation/standalone/init_cable_mod.F90:USE cable_types_mod,         ONLY: veg, vegin, mp, l_tile_pts
initialisation/standalone/init_cable_mod.F90:  veg%taul(h,1)   = vegin%taul(1,veg%iveg(h))    **BUt this is nt the one defined**
```

**3.**
```
initialisation/standalone/params/init_pftparm.inc:END TYPE vegin_type
initialisation/standalone/params/init_pftparm.inc:TYPE(vegin_type),  SAVE  :: vegin
initialisation/standalone/params/init_pftparm.inc:! Transfer values from io values to vegin
initialisation/standalone/params/init_pftparm.inc:IF ( ANY( ABS( vegin%canst1(:ntype) - rmdi ) < EPSILON(1.0) ) )
```
