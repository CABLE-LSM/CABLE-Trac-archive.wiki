**subroutine EffectiveExtinctCoeff()**

DO i = 1,mp
  DO b = 1, 2

    if( present(mask)) then
      if( mask(i) ) Eff_ExtCoeff(i,b) = ExtCoeff(i) * c1(i,b)
    else
      Eff_ExtCoeff(i,b) = ExtCoeff(i) * c1(i,b)
    endif

  enddo
enddo

**End subroutine EffectiveExtinctCoeff**


[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/temp/EffExtinction_coeffs)
