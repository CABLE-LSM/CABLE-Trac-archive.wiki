### Committee update - re: JAC status

Following UKMO visit:

On the one hand we are very ready to go, like for the October release. 

JULES have maintained three things we must do and relaxed some others.


 ### 1. 
They don't want CABLE talking to the outside world - which is understandable. And actually we want the same thing. For CABLE to be an alternative science platform within the JULES framework, and ultimately the UM.

We are part way to achieving this anyway. In ACCESS1.3 we read cable.nml from within CABLE and also read in the veg/soil parameters from text files. In ACCESS-CM2 cable.nml is defined in the rose suite but it is still read from within CABLE. The veg/soil params are declared like namelist variables that can potentially be over-written at runtime however I never got around to implementing a namelist reader outside of CABLE. Danny has done this in JAC. We dont have the cable.nml reader yet ANDwe should split his up anyway into smaller namelists - But even if we can't get it done - we can simply hard-wire the configuration. 

 ### 2. 
They have never been happy about CABLE not being reproducible - as a result of dodging the radiation/albedo call on the first timestep.

JAC doesn't actually have CABLE in it. I have another version HAC(k) which is actually the JAC code but rather than gathering up the parts of it I can use, (I think the added CABLE prognostics aren't there are they?) I have just Hacked it together as  in ACCESS-CM2. So in short CABLE is there and I modified things so we can call radiation/albedo on the first timestep now.


 ### 3. 
If we are going to use JULES components (for e.g. for Surface fluxes over sea-ice) then we call the entire JULES routine. IF we co-opt only a part of a routine (for e.g. sf_exch_jls) then we are to make our own copy and maintain this ourselves. 

Again in my Hacked version I have made these changes - but they are following CM2 - so might not be 100% appropriate AND definitely they are not commensurate with the above stipulation. However - news on this front - Martin Best at the MO is currently working on separating  the calls to JULES sea-ice and land. Meaning that we will then much more elegantly/easily be able to distinctly call jules sea-ice and cable land. 


## More Good news
The stringent rules we perceived around coding standards, documentation etc have been relaxed. By coding standards I don't mean things like cosmetic white-space - I mean more cumbersome things like dissolving WHERE statements and stuff.

## Even Gooder news
The UM systems manger (Richard), the guy who makes the final call, recommends that we ignore LFRic compliance. 


## The Bad news
There still is going to be some work to do on coding standards. Like dissolving *NESTED*  WHERE statements. Honestly I have never heard of anyone who likes these.

There is a reasonable chance that we will get knocked back when they actually see how bad CABLE is and have to make that call. Expanding on this - The idea for CABLE types may have been sound and at one stage even used appropriately but now it basically amounts to hundreds of global variables throughout CABLE. Elevating this to JULES top-level is not  good idea. This would simply be promoting hundreds of global variables throughout JULES. 

I am pretty sure that Richard underestimated how ubiquitous and extensive these types are. Also he is under the impression that the space can just be de-allocated when we leave CABLE.

One thing that is (at this time) 100% out is that LFRic will not let us pass types. Either to CABLE or around CABLE. There is a chance that this rule might be relaxed but again, I dont think Richard realizes how ubiquitous and extensive these types are in CABLE.


## The Badder news
Whilst Richard reckons we can ignore LFRic (for now), JULES is not. They will be compliant. How this is managed I am not sure but it creates a dilemma for us. We will effectively be asking them to host a climate only model, possibly requiring altered argument lists etc throughout JULES and this might get our early parole revoked.

## My conclusion
By the time LFRic comes around (post AR7 for climate) CABLE will need significant overhaul. So significant this will not only alter how CABLE looks but probably break capability. Even offline CABLE. Not that these things are not fixable at some expense.

We can "possibly" get away without doing (or at least starting) this major overhaul for JULES 5.6.

My position is that we go for it. We will HAVE to one day. The alternative is JaC dies with the UM. We might even HAVE to comply sooner than expected when the UM systems team actually reviews CABLE as is. In my view the future of CABLE is with ACCESS. This future is immensely fortified if NWP ACCESS variants are included. Meaning LFRic compliance by the middle of next year. This means breaking CABLE probably before the middle of next year. It sounds dramatic but I think realistically there will be little impact relative to the potential gains. It has been suggested that this may/will break CABLE in other modes. It won't but it will mean that they cant (at least easily) update their version of CABLE. Honestly though - how up to date are the majority of users anyway and/or intending to update any time soon.  

Actually - I think we might be able to partially do it without breaking anything.
