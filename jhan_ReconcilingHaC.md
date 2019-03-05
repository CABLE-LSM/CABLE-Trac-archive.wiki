## Reconciling with chages already made in HaC:

Excluding CABLE which is entirely added and util directory which have no modifications in the CMIP6 version

```
control
initialisation
params  
```
```
io - has no modifications in the CMIP6 version but does in HaC
```
```
science 
```

**control**

[Comparing CMIP6 to HaC](https://trac.nci.org.au/trac/cable/wiki/jhan/ReconcilingHaCcontrol)

**initialisation**

[Comparing CMIP6 to HaC](https://trac.nci.org.au/trac/cable/wiki/jhan/ReconcilingHaCinit)

**science**

[Comparing CMIP6 to HaC](https://trac.nci.org.au/trac/cable/wiki/jhan/ReconcilingHaCscience)

Modifications in CMIP6 version:

```
shared/allocate_jules_arrays.F90
um/read_jules_namelists_mod.F90
um/surf_couple_read_namelists_mod.F90
```

Modifications in HaC version:

```
shared/allocate_cable_arrays.F90
standalone/ancillaries/init_ancillaries.inc
standalone/ancillaries/init_ancillaries_mod.F90
standalone/ancillaries/init_cable.inc
standalone/grid/init_model_grid.inc
```





[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/ModificationsToJULES)
