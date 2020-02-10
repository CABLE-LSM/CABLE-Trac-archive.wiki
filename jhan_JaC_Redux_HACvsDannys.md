## Compare HAC5.7 to Danny's 940

### i.e. trunk_5.6_Dannys_mergeHAC_dos VS dannyeisenberg/vn5.6_front-end/ src @@16693

Where HAC-5.7 is working and verified JULES-5.6+CABLE+Danny's Ticket 940 branch in readiness for 5.7

[Total raw diffs:](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/HACvsDannysRawDiffs)

## src/ directory:

```
1. io/
2. initialisation/
3. util/
4. params/
5. control/
6. science/
7. science_cable/
```

## SAME as HAC
```
1. io/
6. science/
```

## ONLY in HAC
```
7. science_cable/
5. control/cable/
```

## From HAC
```
3. util/cable/ has versions that replace versions in 940.
4. params/cable/ has versions of *constants that replace versions in 940.
```

#### control/
```
5. Translate changes in update_mod* Probably just an IF/THEN/ELSE block


5. Translate/migrate changes in control.F90 - some things need to be across surf_couple_*. Others don't and we can USE them at that level.
```

## 2. initialisation/



