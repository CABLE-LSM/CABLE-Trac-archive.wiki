# init()

call [init_cable(frac_surft)](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/init_cable) (calls 4 other new routines AND uses data from 1)

call [init_ancillaries( ..., progs_data%snow_surft, ...)](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/init_ancillaries)

call  [init_params()](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/init_params)

```
call init_cable_surface_types() [not shown here- reads namelist]
```



### def_cable_grid()

```
!defines mp, then....
call init_active_tile_mask_cbl()
```

