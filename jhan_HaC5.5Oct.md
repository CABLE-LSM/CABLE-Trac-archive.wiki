# HAC vn 5.5 October

[Archived Earlier ramblings](https://trac.nci.org.au/trac/cable/wiki/jhan/HaC5.5Oct/Archive)

[Script](https://trac.nci.org.au/trac/cable/browser/branches/Users/jxs599/HAC/MapHAC2trunk.sc) for mapping/syncing files between HAC and the trunk/ has been organized.

#224 re-organizes trunk into infrastructure format adopted by HAC.

#226 attempts to make all the files the same. The key differences are:

 * removal of types
 * USEing modules 

It was necessary for JAC to organize CABLE-HAC to facilitate calling cable_rad_main on the first timestep (avoided in CMIP 5 & 6). This amounts to 

 * triggering "sunlit" off (cosine of) zenith angle
