## Compare HAC5.7 to Danny's 940

### i.e. trunk_5.6_Dannys_mergeHAC_dos VS dannyeisenberg/vn5.6_front-end/ src @@16693

Where HAC-5.7 is working and verified JULES-5.6+CABLE+Danny's Ticket 940 branch in readiness for 5.7

[Total raw diffs:](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannysRawDiffs)

## src/ directory:

```
 io/
 initialisation/
 util/
 params/
 control/
 science/
 science_cable/
```

## SAME as HAC
```
 io/
 science/
```

## ONLY in HAC
```
 science_cable/
 control/cable/
```

## From HAC

params/cable/ has versions of *constants that replace versions in 940.
util/cable/ has versions that replace versions in 940.

### control/update_mod*

Translate changes in update_mod*
Translate/migrate changes in control.F90


