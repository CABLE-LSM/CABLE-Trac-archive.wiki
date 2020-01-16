# CABLE-JAC Meeting January 15th 2020

[Richard's email in full](https://trac.nci.org.au/trac/cable/wiki/jhan/JaCAux_Dec2019_Richard)

Reducing this to agenda points:

## Update

1. Martin’s work all but done

2. Mar-May development window closed Spring Release (WHY? - Branches will likely struggle to merge cleanly across this release)

    * Note: Same as the issue we have right now with #224, #226*
 
**Possible** impacts include:
  * Removal of USE statements from the science code such that all fields (variables on land_pts etc) are passed by argument
`Comment:byJhan::This is done for albedo/radiation. We can flag this for the rest of the code` 
    

  *** The bundling of these fields into TYPEs to keep argument list sizes down**

`Comment:byJhan::This initially sounds like a big change from what we have heard and possibly saving us from doing anything. After further thought I believe it actually does the opposite and forces us to ditch types.`
----------------------------------------------------------------------------------------------------

**Therefore we need to think about how we wrap the CABLE integration into the timeline to avoid project conflict
**

## To Do

 * Get CABLE in before then



 * Dependency on Martin’s land/sea separation work 

 ## * A detailed (ticket-level) plan of the required CABLE integration work.

[1 Proposal 1:](https://trac.nci.org.au/trac/cable/wiki/jhan/JaCAux_Proposal)  

[https://trac.nci.org.au/trac/cable/wiki/jhan/JaCAux_Proposal Minutes:](https://trac.nci.org.au/trac/cable/wiki/JACmeetingJan15th2020Minutes)  
