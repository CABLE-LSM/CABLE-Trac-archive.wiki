## jules()
` call init()`

## init()
`call init_cable() `

```
call init_cable_surface_types() [not shown here- reads namelist]
```


## init_cable()

```
CALL init_cable_runtime_options() [shown here- precursor to namelist dec]
```

`CALL def_cable_grid(mp)`

` CALL init_cable_params`

## def_cable_grid()

```
!defines mp, then....
call init_active_tile_mask_cbl()
```
