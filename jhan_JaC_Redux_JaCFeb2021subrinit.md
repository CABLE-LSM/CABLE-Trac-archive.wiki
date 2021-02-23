# init()

call [init_cable(frac_surft)](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/init_cable) (calls 4 other new routines AND uses data from 1)

call [init_ancillaries( ..., progs_data%snow_surft, ...)](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/init_ancillaries)

call  [init_params()](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021/init_params)

```
CALL allocate_soil_parameter_type(soil, mp)
CALL allocate_veg_parameter_type(veg, mp)
CALL init_cable_veg()
CALL init_cable_soil()
```

`CALL `

```
call init_cable_surface_types() [not shown here- reads namelist]
```


# init_cable()

```
CALL init_cable_runtime_options() [shown here- precursor to namelist dec]
```

`CALL def_cable_grid(mp)`

` CALL init_cable_params`

### def_cable_grid()

```
!defines mp, then....
call init_active_tile_mask_cbl()
```

