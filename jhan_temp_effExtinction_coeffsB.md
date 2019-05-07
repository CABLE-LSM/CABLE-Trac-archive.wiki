**subroutine ExtinctionCoeff_beam(...)**

...

...

```
! retain this initialization for bare soil
ExtCoeff_beam = 0.5
!use sunlit_veg_mask? atleast veg_mask
   ! SW beam extinction coefficient ("black" leaves, extinction neglects
   ! leaf SW transmittance and REFLectance):
   WHERE (veg_mask .and. Coszen > Ccoszen_tols ) &
      ExtCoeff_beam = xphi1 / Coszen + xphi2

   WHERE ( abs(ExtCoeff_beam - ExtCoeff_dif )  < 0.001 )
      ExtCoeff_beam = ExtCoeff_dif + 0.001
   END WHERE

   WHERE( Coszen < Ccoszen_tols )
      ! higher value precludes sunlit leaves at night. affects
      ! nighttime evaporation - Ticket #90 
      ExtCoeff_beam = 1.0e5
   END WHERE
```
**End subroutine End ExtinctionCoeff_beam**



[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/temp/Extinction_coeffs)

