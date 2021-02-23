The program starts at jules() when Jules.exe is executed:

 # jules()
....

....

call [init()](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021subrinit)

...
...

Do timestep=start,end

  call control()

End

....


# init()
`call init_cable() `

`CALL init_ancillaries( ..., progs_data%snow_surft, ...)`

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

### init_cable_params()

```
CALL allocate_soil_parameter_type(soil, mp)
CALL allocate_veg_parameter_type(veg, mp)
CALL init_cable_veg()
CALL init_cable_soil()
```
