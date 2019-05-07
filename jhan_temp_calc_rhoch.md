**SUBROUTINE calc_rhoch(...) **

...

...
```
   c1(:,1) = SQRT(1. - taul(:,1) - refl(:,1))
   c1(:,2) = SQRT(1. - taul(:,2) - refl(:,2))
   c1(:,3) = 1.

   ! Canopy C%REFLection black horiz leaves
   ! (eq. 6.19 in Goudriaan and van Laar, 1994):
   rhoch = (1.0 - c1) / (1.0 + c1)
```

**END SUBROUTINE calc_rhoch**



[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/temp/common_init_rad)
