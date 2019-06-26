## Committee update - re: JAC status

Following UKMO visit:

On the one hand we are very ready to go, like for the October release. 

JULES have maintained three things we just do and relaxed some others.


 ## 1. 
They don't want CABLE talking to the outside world - which is understandable. And actually we want the same thing. For CABLE to be an alternative science platform within the JULES framework, and ultimately the UM.

We are part way to achieving this anyway. In ACCESS1.3 we read cable.nml from within CABLE and also read in the veg/soil parameters from text files. In ACCESS-CM2 cable.nml is But even if we can't get it done - we can simply hard-wire the veg/soil parameters as 

 ## 2. 
They have never been happy about CABLE not being reproducible - as a result of dodging the radiation/albedo call on the first timestep.

 ## 3. 
If we are going to use JULES components (for e.g. for Surface fluxes over sea-ice) then we call the entire JULES routine. IF we co-opt only a part of a routine (for e.g. sf_exch_jls) then we are to make our own copy and maintain this ourselves. 


However, there is a reasonable chance that we will get knocked back when they actually have to make that call. So on the other hand, we perhaps should do the work, or at least as much of it as we can now. An argument for this is that we will absolutely have to do this work to be LFRic compliant. An argument against is that it will dramatically change CABLE




[Previous](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux)
