**subroutine ExtinctionCoeff_dif(...)**

...

...

```
ExtCoeff_dif = 0.7

   WHERE ( veg_mask ) ! vegetated
      ! Extinction coefficient for diffuse radiation for black leaves:
      ExtCoeff_dif = -LOG( SUM(                                                   &
                  SPREAD( CGAUSS_W, 1, mp ) * EXP( -xk * xvlai2 ), 2) )       &
                  / canopyVlaiw

   END WHERE
```
**End subroutine ExtinctionCoeff_dif**


[[Previous|jhan_temp_Extinction_coeffs]]

