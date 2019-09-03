#### Discussion
```
1. Jhan & Danny to update us on JaC progress
```

Danny gave the committee a brief update on the current progress with JaC as various members have missed recent meetings. In particular, there were two discussed themes: (i) the need to allocate/deallocate every variable at each timestep to interface with the UM; and (ii) the need to revisit and clean up CABLE's current structures.

```
2. Claire to provide an update on CABLE-WRF 
```

Claire outlined the current status of CABLE in WRF, which is currently version 2.3.4 + some additions from Mark's GW. There is a paper that has recently been submitted for review, outlining the recommended configurations.

Claire then explained the steps involved to bring the CM2 (or trunk) into the WRF framework. It was decided that the committee should email CABLE users to alert them to CABLE-WRF and ask them to get in contact with Claire. Action: **Martin**.

Martin raised the issue of the need to incorporate recent GW fixes into the trunk so that they get passed through to CABLE-WRF. Action: **Martin** to ensure Mengyuan and Danny liaise with Claire on this issue

```
3. The CABLE annual science meeting?
```

Proposal to have this meeting in March 2020.

```
4. Discussion about fixes Martin has implemented to run CABLE GSWP3 offline
```

The committee proposed that once these fixes are in the trunk, we should retag the CM2 branch. Action: **Jhan** and **Martin**.

```
5. Discussion about tickets.
```

Martin raised the need to cull some of the historic 

```
7. Spamming CABLE users re: committee meetings. (Lets fix dates for the meeting - the second Tuesday of the month. Grab a "permanent" meeting link etc)
7.2 Also "The Committee members" - https://trac.nci.org.au/trac/cable/wiki/CableMembers
```

This should be set up already for the first Tuesday in every month, but verify - and also verify consistent webex - it isn't so webex has to be updated in monthly spam to users anyway.

#### Push to trunk ?


```
Ticket #222 Climate from zero
```

Discuss this with Martin and Vanessa. Was originally FALSE, changed to TRUE following a crash Ian found and we moved it to TRUE, but the details are forgotten. 

```
Ticket #221 Fixes to make MPI GSWP3 runs work. Still an issue with the Or flag.
```
Corobborate with Martin that this indeed fixes the issue broadly? Indication in the ticket that there is a 2nd issue unresolved, **Martin** ticket this issue seperately and push the first fix here?

```
Ticket #219 has added Ci:Ca as an output variable
```

Push

```
Ticket #200 4d vars - this is an issue as it is not ALMA compliant 
```

Discuss with **Gab** as he is most familiar with the issue and potential fix.

-----------------------------------------------------------------------

```
Ticket #217 Proposed Structure of CABLE 3
```

Separate the issue into code changes and directory structure changes. *'Jhan* To implement in HAC - pass elements of Derived Data Types.

```
Ticket #218 is about the C3/C4 split in the canopy code. Martin has created a branch with this in and tested it.
```

**Martin** and **Ying-Ping** need to discuss this issue


[Previous](https://trac.nci.org.au/trac/cable/wiki/CableCommittee)
