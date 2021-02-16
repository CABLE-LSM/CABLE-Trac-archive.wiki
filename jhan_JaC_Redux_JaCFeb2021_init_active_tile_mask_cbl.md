## init_active_tile_mask_cbl() 

!jhan: needs revision to only call once and use/pass L_tile_pts
!Uses L_tile_pts from central location location. Likely USEd from here as well. Hence replication
!Remove SAVE attr later. USEs ainfo, replace with pass. Started at higher level already

```
!H! remove SAVE attr later
  !mask TRUE where tile fraction is greater than zero
  LOGICAL, allocatable,SAVE :: L_tile_pts(:,:)

contains
```

```
SUBROUTINE init_active_tile_mask_cbl()

USE cable_types_mod,          ONLY: l_tile_pts_types => l_tile_pts
USE ancil_info,               ONLY: ainfo, land_pts
USE jules_surface_types_mod,  ONLY: ntype


! Determine active tiles map
IF ( .NOT. ALLOCATED(l_tile_pts)) ALLOCATE( l_tile_pts(land_pts, ntype) )

l_tile_pts(:,:) = .FALSE.

DO j = 1, ntype
  DO i = 1, land_pts
    IF ( ainfo%frac_surft(i,j)  >   0.0 ) THEN
      l_tile_pts(i,j) = .TRUE.
    END IF
  END DO
END DO

l_tile_pts_types = l_tile_pts
```
