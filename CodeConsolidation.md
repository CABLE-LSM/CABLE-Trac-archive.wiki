## Code consolidation status and plans, July 2016

Code development is happening across multiple branches. Much is independent but some (often 'minor') fixes may have implications for other users/developers. We need a strategy for code consolidation and testing across applications.

Major development work is largely confined to the following groups/branches/tickets:

### Vanessa and Lars' work

Branch: https://trac.nci.org.au/trac/cable/browser/branches/Share/Tickets2015/49-SLI/tr1714_b

Tickets: #18 (SLI), #61 (POP), #73 (bug fix), #90 (bug fixes/improvements - general CABLE), #93 (photosynthesis/transpiration coupling), #94 (technical capability)

Documentation: SLI paper, POP paper, recent GMD paper

Status: 

SLI: code isolated by switch, cable_user%SOIL_STRUC = 'sli', confirmed [?] no impact if switched off so can go into trunk

POP: code isolated by switch, cable_user%CALL_POP, to confirm [?] that no impact if set to FALSE, then can go into trunk

Bug fixes/general CABLE code improvements (#73, #90, #93): compatibility/overlap/issues for other developments, implications across all applications

Technical capability: See notes in ticket. Generally additional capability and tried not to impact functioning of original code. Has 'resurrected' some of the 
netcdf related routines (potential overlap with anyone else?)

### Ying-Ping, Bernard and Chris' work

Branch(es): 

Tickets:

Documentation:

Status:

### Mark's work

Branch: https://trac.nci.org.au/svn/cable/branches/Users/mrd561/CABLE-trunk 

Tickets: #86

Documentation:

Status:

### Long-standing tickets - potential bugs

#7 large betaroot

#37 hard-wired vegetation numbers (lakes/ice)

#57 snow initialisation in offline (is this still a bug?)

#60 still relevant?

#62 offline albedo - still relevant?

#66 Initialisation of soil%pwb_min for offline

#67 Allowing for zetar going to zero

#68 Soil texture initialisation in online version

#70 Initialisation of owetfac



### Long-standing tickets - potential improvements

#33 Writing namelist variables to output

#39 need for vbeta

#40 froot reconciliation across versions (offline/online)

#44 typo in FWSOIL_SWITCH name

#55, #83 single/double precision consistency

#71 initialisation in soilsnow

#74 initialisation of ktau counters in offline MPI version

#82 carbon conservation. Both VH and YPW have potential fixed this but VH version improves but doesn't completely resolve problems in ACCESS runs and YPW version yet to be tested for ACCESS.
