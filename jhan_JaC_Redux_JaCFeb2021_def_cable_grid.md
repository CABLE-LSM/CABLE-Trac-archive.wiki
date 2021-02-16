== def_cable_grid(mp, surft_pts)==

```
!subrs
USE init_active_tile_mask_mod,        ONLY: init_active_tile_mask_cbl
!data: available outside of a type
USE ancil_info,           ONLY: surft_pts

IMPLICIT NONE

INTEGER :: mp
INTEGER :: surft_pts

!-----------------------------------------------------------------------------
! Description:
!   Allocates the CABLE model arrays using sizes determined during
!   initialisation
!
! Code Owner: Please refer to ModuleLeaders.txt
! This file belongs in CABLE SCIENCE
!-----------------------------------------------------------------------------

! Determine the number of active tiles
mp = SUM(surft_pts)
```


[CALL init_active_tile_mask_cbl](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/init_active_tile_mask_cbl)()
