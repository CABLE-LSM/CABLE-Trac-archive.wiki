## Initialization

For both LSMs there are prognostic variables and parameters that are required to have finite, sensible appropriate values at the beginning of the first timestep.

These are read from the I/O.

These are the only variables for which it is appropriate to "initialize" at timestep=0. i.e. before the first timestep. As they either need:

 * a correct (time-dependent) value from the preceding timestep
 * a time-independent value that serves as a parameter  

In the standard lsm_id='JULES' case, these are all read in the IO and the corresponding JULES variables/parameters populated.
 
In the analagous lsm_id='CABLE' case in ACCESS-CM2, and indeed in HaC, these are also all read in the IO and the corresponding JULES  *1 variables/parameters populated.
These are then passed onto CABLE at the time CABLE is called. Considering the two cases separately; the time-independent parameters and the prognostics.

NOTE: This is from the top of my head so by no means an exhaustive list

#### Time-independent parameters

There are those which we get from JULES, and those which we GET from CABLE.

Firstly, the ones we get through JULES. Whilst there is no harm in doing so, it is redundant to assign these to their CABLE counterpart on every timestep. And so we have a bunch of IF( first_call ) checks all around the place. However, these only persist because we have these SAVE attribute in place.

The time-independent parameters that come to mind are the soil parameters. We pack and unpack these from JULES. Online the UM provides global ancillaries for these. In contrast, CABLE (offline) sets these same soil properties on a per soil type basis. However, we are happy to use the JULES values for ballpoints EXCEPT permanent ice points. Why I am not sure, however this means that we still read to soilin%. We only actually use soilin% values for ice - **SO my suggestion is lets just configure the ancillary.** However this also means that for JULES and CABLE we would be introducing separate ancillaries. 

At any rate soilin and vegin (in ACCESS-CM2) were read from within CABLE. These should and have been moved to JULES IO level. Whether we map these from soilin(vegin) % onto soil(veg)% is not a huge deal. However,it would make more sense to only do the mapping once.

 Again at any rate if we are no longer going to at least SAVE derived data types, we are going to have to pass soil(veg)% from the control() level.





#### Prognostics

I'll discuss two different classes of variable prognostics. The ones that already exist within JULES and we co-opt and the one that CABLE introduces, (phys only) these are the tiled soil prognostics.

In both cases these need to be passed up and down from control() level. Which they are. The CABLE introduced prognostics are *1 originally in JULES format. This is because we are not going to rejig the entire reconfiguration process to read "mp" restarts.


--------------------------------------------------------------------------

In contrast to "initialization" from I/O at timestep=0, (i.e. vegin,soilin -> veg,soil), CABLE initialization per timestep is done in the interface (cable_um_init_*). Theseroutines are currently in initialisation/ BUT perhaps this is not the best place for them and we should find these a new home. This location would be better suited to mapping routines for vegin -> veg.
