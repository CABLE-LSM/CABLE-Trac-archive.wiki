## Minutes 

#### Discussion

**1. Jhan & Danny to update us on JaC progress**

  The version of CABLE in both HAC5.7 and the proposed trunk@NCI are identical.

  In HAC5.7 the differences between using this code and that from a few moths ago are non-existent.

  In the proposed trunk@NCI the differences between using this code and the current trunk are [minor.](https://accessdev.nci.org.au/p66/jxs599/CABLE/2020/Ticket250/MGK_benchmarking/trunk_vs_test_jxs599/) 

  However, there appear to be greater differences in soil evaporation, especially at sites where there're may be snow.

  Ian suggested updates to %cls variable which might cause such a difference and potentially not treated equivalently in the trunk and the revised structure version. (Jhan will look at this)

  Suggested more comprehensive plotting available through PALS. (Gab and Jhan to implement this)

**2. Gab & Martin to update us on Benchmarking progress**

  Gab and Danny to port ILAMB capability to enable global benchmarking.

  UKMO to get onboard with the benchmarking project.

**4. CABLE-CASA-CNP **

  YingPing satisfied that he HAD a "working" version, however it seems to have mysteriously stopped working.

**5. Was there a date for the annual science meeting?**

  Suggestion is to have a virtual hack-a-thon in place of an annual science meeting. For next meeting members should prepare a draft agenda of what the hackathon should cover.
 

** Tickets added since last meeting**

#249 - revise subversion revision number/status checking

[Ticket report](https://trac.nci.org.au/trac/cable/query?time=02%2F07%2F20..09%2F09%2F20&groupdesc=1&group=milestone&col=id&col=summary&col=type&col=status&col=priority&col=milestone&col=component&report=9&order=priority) of tickets added since last meeting.

** Tickets remaining open for time being** pursuant to progress with #250

*(I'm starting these now, once the MPI side of #71 checks out.)*
```
#248 - CASA spinup

#245 - related to the above

#242 - related to above spinup 

#243 - CASA allocation bug

#239 - Vcmax flag issue

#241 - Negative NPP fix
```

## CABLE committee meeting minutes - July 21st

These minutes are notes taken during the meeting. Please feel free to edit them further. In **bold** are actionable items.

Progress:

  * Not a great deal of progress due to Jhan being on leave, working on the Restructured CABLE. Jhan and  Danny to **co-ordinate a shared development plan.** (Jhan and Danny)

  * Specifically with regard to benchmarking - Gab, Martin and Jhan, are to i nvestigate further. Specifically Jhan will attempt to **use Benchmarking tools** devised by Martin and Gab. (Jhan)

------------------------------------------------------------------
NO progress:
 
  * Ying-Ping wants to implement offline run of CABLE with ACCESS configuration. **Clarification of soil texture parameters required.** (Jhan) [investigate - old Ticket mentioned by Rachel]
 
  * **what branches work with what?**

     Contact active developer groups - e.g. Juergen - trendy? (Jhan)
