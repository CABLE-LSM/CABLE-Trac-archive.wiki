## xk

xk = F(xphi1, cos3, xphi2)

!xphi1

!xphi1 = 0.5 - veg%xfang * (0.633 + 0.33 * veg%xfang)

!xphi2

!xphi2 = 0.877 * (1.0 - 2.0 * xphi1)

!cos3

!cos3 = COS(C%PI180 * (/ 15.0, 45.0, 75.0 /))
