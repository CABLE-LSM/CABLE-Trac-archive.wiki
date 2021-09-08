# Building parallel CABLE

Both the serial and parallel executable for CABLE offline are built in the `offline/` directory by executing 
`build3.sh`. To build parrallel model execute: 

```
.//build3.sh mpi
```

`build3.sh` loads modules for Fortran compilers and NETCDF packages, sets compiler flags, then compiles 
using both `Makefile` and `Makefile_mpi`. `Makefile` compiles CABLE code that is common to serial 
and parallel CABLE. This includes all of the `science/`, `util/`, and `params/` code.  
`Makefile_mpi` is then called which compiles the parallel drivers and links everything together to produce an 
executable `cable-mpi`.


[Building seriall CABLE](https://trac.nci.org.au/trac/cable/wiki/CableUserGuide/CBL3/Offline/Building/serial)  |. [Back to Building Offline CABLE](https://trac.nci.org.au/trac/cable/wiki/CableUserGuide/CBL3/Offline/Building)  
