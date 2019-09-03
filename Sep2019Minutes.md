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

Martin raised the need to cull some of the historic tickets, many are years old and "aspirational". Action: **Martin** to make a list to remove. There was also a follow-up discussion on how we can better use the existing trac tools to more clearly show urgent tickets.


#### Tickets

Due to Jhan's absence, the only ticket discussed was the C3/C4 split. 

```
Ticket #218 is about the C3/C4 split in the canopy code. Martin has created a branch with this in and tested it.
```

Ying-Ping agreed with Martin that the existing code was fine, this ticket can be closed. Action: **Jhan**


[Previous](https://trac.nci.org.au/trac/cable/wiki/CableCommittee)
