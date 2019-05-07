This is the same subroutine called to calculate both direct beam and diffuse components. 
However in the case of direct beam radiation, the extiction co-efficient remains effectively un-defined except for in the presence of both vegetation and sunlight. 

**subroutine EffectiveExtinctCoeff(...)**

...

...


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
