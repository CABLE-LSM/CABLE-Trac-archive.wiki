#### Discussion

0. Prasantha from the Bureau of Meteorology - reply to general query 

**- addressed for now by Rachel responding with links to CABLE wiki etc**

1. Jhan & Danny to update us on JaC progress

**- In the process of moving cable types (canopy% etc) to top level in JULES**

2. Gab & Martin to update us on Benchmarking progress

** - Gab and Martin had meeting with UKMO advancing collaborative efforts to establish benchmarking of both CABLE and JULES**

3. Analytical spinup does not work - MDK has been in discussions with YP, stalled progress. - Update?

** - ~5 Tickets below all contribute to this effort. These bug fixes to be pushed to trunk **

4. NESP2 dicussions/proposals have been started

** - flagged for consideration**

5. #244 applies to JAC mainly (Danny and Jhan to discuss independently) BUT is 2 months old, next #243? 

** - (Danny and Jhan to discuss independently)**


#### Still Outstanding - don't expect resolution today

 Proposed closed release - establishment of release cycle


**Proposed Closed Release**
```
#224   - Implement JAC structure
       - Bitwise Comparable - see Ticket

#226   - Within JAC structure re-write files
       - Bitwise Comparable - see Ticket
       - Next Stepping stone towards syncing CABLE trunk with HAC/JAC
```

Gather for closed release:
```
#227   - IF loop bug trapped by Martin

#228   - CNP fixes - unphysical trapping NOT in trunk?
```

Preferable for closed release:
```
#230   - Establish Consistent treatment of Radiation "bands". vis/NIR, beam/diffuse - AT ToDO implementation stage''
```

** - see "Key Action Items" below **



4. Status of proposed CABLE meeting. CLEX attendance.

Potential dates:

9-10 Jun ; 16-17 Jun ; 21-22 Jul; & 28-29 Jul


### Tickets agreed to push these to trunk

#248 - CASA spinup

#245 - related to the above

#242 - related to above spinup 

#243 - CASA allocation bug

#241 - Negative NPP fix

#200 - 4d vars - this is an issue as it is not ALMA compliant -? **This needs to be addressed along with the time co-ordinate issue. Gab is best placed to co-ordinate this fix**

### Tickets agreed to action

#38 - given the manual was converted to HTML, shouldn't this now be closed?

** Martin and Jhan to organize alternative to this Ticket remaining eternally open **

#71 - init...5 years old, what is the status here?

#82 - is this still relevant? [RML: brought ticket up to date. Fixed in ACCESS-ESM1.5/CABLE2.4 but changes may need to be brought into trunk]

** Jhan to discuss this with Tilo and assess how much also addressed in Martin's Tickets above **



### Tickets requiring further revision

#92 - also not clear on what the status of this is?

#239 - Vcmax flag issue


## Key Action Items

** Jhan to draft document for distribution amongst committee members outlining proposed new structure (motivation/ramifications/etc). Following consultation this "proposal" will be distributed amongst CABLE community **

[Previous](https://trac.nci.org.au/trac/cable/wiki/CableCommittee)
