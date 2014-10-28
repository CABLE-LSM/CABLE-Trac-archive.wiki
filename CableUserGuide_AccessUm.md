
# 4 CABLE: ACCESS/UM

In this section we discuss building CABLE as a library (Section [CableUserGuide/AccessUm 4.1]), linking it into the UM for ACCESS (Section
[CableUserGuide/AccessUm 4.2]) and then running CABLE *online* (Section [CableUserGuide/AccessUm 4.3]) in this host model. The *host* machine 
is that server hosting the UMUI. The *target* machine is the machine on which you will be building and running ACCESS1.3 + CABLE (ACCESS1.3b).
We assume that the host and target machines are *accessdev.nci.org.au* and *raijin.nci.org.au*, respectively. 
## 4.1 Building CABLE for the UM

Having downloaded CABLE, go into the UM directory (*cd UM*/). Other than source code, this directory
contains a Makefile (*Makefile_CABLE-UM*), and an executable build script (*build.ksh*).

The first step in the CABLE build process is to determine what Fortran compiler you use and what
compile flags to prepend to the build, and the location of netcdf files to be linked. This is automatic for 
*raijin.nci.org.au* which is where most/all ACCESS+CABLE jobs are currently being run. Otherwise
*build.ksh* will prompt you for these details, and if you so choose, will save these details to the script. If
this is a machine that you believe CABLE should support for all users then please email us at
*[mailto:cable_help@nf.nci.org.au cable_help@nf.nci.org.au]* and we will make the changes permanent. Remember that you will need to checkout and build the CABLE code on the machine that you intend to run the model on, even if you
usually run the UMUI on another machine.

The second step for *build.ksh* is to gather the files appropriate for building. The script creates a hidden
directory called .*tmp* if there isn’t one already, and copies everything into .*tmp*. You should never go
into the .*tmp* directory. One of the features of the build process is that only source files which are
modified are re-built, and their dependents. This is possible because the .*tmp* directory is overwritten
by *build.ksh*, preserving timestamps of the source files from their original location. Moreover, if you
change the files in .*tmp* directly, those changes will not be picked up by the next build and worse still,
they will be overwritten and lost.

For working copies of CABLE that are under version control, the build script passively queries what
revision number you have and writes this to a hidden file in your home directory. This revision
number is then included into the output log. This is far from foolproof, and should only be used as a
guide. Some obvious flaws in this methodology are that the timing of multiple builds and subsequent
runs may render the revision data sent to the output file incorrect. The revision number written to the
output file reflects the last time you *svn updated* your working copy, which could be misleading. The
build script also queries the *status* of your working copy. The output log then contains the result of this
query. If there are any local modifications, then the first ten modified files are displayed. At least then
you will know that the code being built is not *only* the revision reported. We have decided this method
to be preferable to the built in *svn substitution* method.

Next build.ksh submits, *Makefile_CABLE-UM*, which basically submits the compile instructions. You will
probably never have to go into *Makefile_CABLE-UM*, unless you add a file to CABLE. Finally *,* the build
script creates a library, *libcable.a,* from the CABLE object files and copies this library to the CABLE-
AUX/UM/ directory where it will be picked up by the UM build. 
Any existing *libcable.a* here will be copied to a dated backup. Upon execution of the UM, 
*libcable.a*  will be copied to the UM run directory. A dated backup will be created herein as well, should a 
previous *libcable.a* be present. This is also not fool proof but does offer some recourse should it ever be required.

## 4.2 Building the UM with CABLE

In the last section we discussed building the CABLE library (*libcable.a*). Given that *libcable.a* is in place,
building the UM with CABLE basically involves using the UMUI job described in Section [CableUserGuide/AccessUm 4.2.2].At present
we support UM version 7.3.

As discussed in Section [CableUserGuide/ModelCode 6.3], there are four calls to CABLE from the UM. In addition to these four calls,
CABLE affects approximately 40 files in the UM source code. These modifications are generally either
to allow for CABLE to operate with different vegetation types and number of soil levels to the MOSES
land surface scheme, to pass CABLE variables through the UM’s input/output system (STASH), or to
turn off calls to MOSES routines. This UM code is equivalent to that run in ACCESS1.3 CMIP5
simulations [Bi et al., AMOJ, 2013](http://www.bom.gov.au/amoj/docs/2013/bi1_hres.pdf), except for some changes to how CABLE is interfaced with
the UM for CABLE-2.0 instead of CABLE-1.8. Note that this branch also contains the extended tracer
code capabilities described in [Corbin and Law (2011)](http://www.cawcr.gov.au/publications/technicalreports/CTR_035.pdf).The UM source code appropriate for CABLE-2.x on *raijin.nci.org.au* is in the ACCESS UM repository at

  *https://access-svn.nci.org.au/svn/um/branches/pkg/Rel/ACCESS-1.3_CABLE-2.0_replacement/*

For users intending to build ACCESS1.3b using the UMUI (Section [CableUserGuide/AccessUm 4.2.1)], the above branch is linked
in via the specified FCM configuration in the example job. In short, there is no need to ever come into
contact with this ACCESS1.3 code.

### 4.2.1 The UMUI, $CABLE_AUX and .kshrc

The UMUI is designed to run on a machine remote to where the model itself builds and runs. We are
linking a CABLE library into the UM build, and so that library should preferably be built on the same
machine as the UM. The CABLE library is otherwise foreign to the UM, and so the UM build process
needs to be specially configured to look for this library in the proper location. Unlike the GCOM
libraries etc, the CABLE library is potentially subject to frequent change, by different users. Therefore,
we can’t enforce a static location that is general to all users. However, each user can uniquely define a
$ *CABLE_AUX* environment variable that can be used to set the path to their library, or indeed their
installation of CABLE-AUX (Section [CableUserGuide/GettingCable 2.2]) generally. The CABLE library *($CABLE_AUX/UM/libcable.a)* can
then be linked into the UM build. By default, *$CABLE_AUX/UM/libcable.a* is itself a symbolic link to a
standard library we have built for CABLE2.0. This link will be moved and replaced by your own built
library should you build CABLE. Please note that we use the *$CABLE_AUX* environment variable to
derive necessary paths within some scripts as well.

You will need to set the *$CABLE_AUX* environment variable for the shell you use on both the machine
that you are running the UMUI (e.g. *accesscollab.nci.org.au, cherax.hpsc.csiro.au*) and also on the
machine that you are building and running ACCESS (e.g. *vayu.nci.org.au).* Should you use *csh,* for
example, then include in your .cshrc

  *setenv CABLE_AUX **PathToYourCABLE-AUXinstallation*** e.g. $HOME/CABLE-AUX

Note: It is necessary to set the environment variable prior to launching UMUI. To use the default
libraries (pointed to in the default *cable.nml*) or the default ACCESS1.3+CABLE job (described below),
neither copying CABLE-AUX nor setting up these environment variables is necessary.

We use *$CABLE_AUX* on the UMUI host in an over-ride file *(nci_libcable.ovr).* This over-ride file
configures the UM+CABLE build and also appends the path of your CABLE library on the build/run
machine to the necessary build scripts. This over-ride file and also a hand-edit file *(cable_handedits.ed)*
are located in *~access/CABLE-AUX/UMUI,* on *accesscollab.nci.org.au* and *cherax.hpsc.csiro.au,* and
pointed to in the default UMUI job *.* It is unlikely you will want to change these files. However, should
the need arise, or you are submitting UM jobs from another machine, these files are available in the
*CABLE-AUX/UMUI* subdirectory. Note: You may need to reset some paths in the UMUI as well.

Irrespective of whether you are using a default job or not, you will need to set the *$CABLE_AUX*
environment variable in *ksh* (in order to use the ‘top script’ described in Section [CableUserGuide/AccessUm 4.3]), on the machine that
you are building and running ACCESS *.* Include in your .kshrc (or create this file if you do not have one)

  *export CABLE_AUX=*'PathToYourCABLE-AUXinstallation'

Finally, once all hand-edits and over-rides are specified as stated above, *$CABLE_AUX* and .kshrc have
been set, then you can simply process and submit your build job as you normally would.


### 4.2.2 Example UMUI Jobs

The provided example UMUI jobs are equivalent to merged CMIP5 build/run jobs, with modifications
to accommodate CABLE-2.0. These can be obtained through the UMUI, by filtering the user *access* and
then copying required jobs to your own account *.* On *accesscollab.nci.org.au* the experiment ID is *sabb.*
We have provided example jobs to cover three scenarios. Users should only need to change their user
ID, email, possibly the FCM extract directory, the DATAOUTPUT variable in window *Input/Output*
*Control and Resources -&gt; Time Convention and SCRIPT environment variables,* and of course any non-
standard paths which they have set. We have intentionally supplied single jobs to service both build
and run functions. The default setting is to compile and then run.

The first of these jobs *sabba,* is a run only job and is configured to use the executable
*ACCESS1.3_CABLE2.0.exe* in *~access/CABLE-AUX/UM.* This executable was built using the default UM
source code pointed to in the FCM configuration window, and also a pre-built CABLE library
(*~access/CABLE-AUX/UM/libcable-2.0.a*) corresponding to tagged version CABLE-2.0 (trunk revision
#287).

The second job, *sabbb,* is intended for users who may wish to build their own UM code into the final
executable. *sabbb* is configured to use the default CABLE library, *libcable.a,* in *~access/CABLE-AUX/UM.*
In general, *~access/CABLE-AUX/UM/libcable.a* will correspond to the latest stable library compiled
from a *tagged* version of CABLE. 

The third example job, *sabbc,* is intended for users to build their own code, either UM or CABLE, into
the final executable. Should the user wish to use their own UM code, they will need to edit the FCM
configuration section in the UMUI to include a local working copy and/or their own branch in the UM
repository. A user defined CABLE library is included in the build from *$CABLE_AUX/CABLE-AUX/UM/libcable.a*,
where *$CABLE_AUX is* the path to your installation of CABLE-AUX (see Section [CableUserGuide/GettingCable 2.2]).
Note however, that the CABLE-AUX/UM directory contains a link to the default CABLE library. This
link will be replaced automatically by your own *libcable.a*, once it is successfully built.

## 4.3 Running the UM with CABLE

Running a UM job which uses CABLE is effectively the same as running any other UM job. In Section
[CableUserGuide/AccessUm 4.2.2].we described the three example jobs provided. The first of these three jobs executes a pre-built
binary and so is only a run job. The remaining two jobs can be used as either build or run jobs, and are
by default set to “compile and the run”.

The UMUI example jobs include a hand-edit file (cable_handedits.ed) which at runtime allows CABLE
to operate with up to 17 tiles and 6 soil layer, for CABLE to pass variables back through the UM’s
input/output system (STASH) and to switch CABLE on.

One of the very first things CABLE does is to look for its *namelist* file (*cable.nml*). This *namelist*
configures many aspects of CABLE and is discussed in Section [CableUserGuide/Configuration 5.1.1].Note that the offline version of
CABLE uses many more namelist options than the UM code. In the UM, a *top* script, *cable_start.sh*
copies *cable.nml* in *$CABLE_AUX/CABLE-AUX/UM* into the UM run directory on start up, unless there is
one there already. This allows users to be running multiple UM experiments concurrently with
different CABLE configurations. Aside from model options, *cable.nml* specifies the path to essential
input data. For the UM this is the vegetation and soil parameters, copies of which are provided in
*CABLE-AUX/core/biogeophys*.

## 4.4 CABLE output from ACCESS simulations

CABLE output from ACCESS simulations is handled through the UM Storage Handling and Diagnostic
System (STASH). A large range of variables can by output at user-defined spatial and temporal
frequencies. These are set through the UMUI under *Atmosphere/STASH/STASH. Specification of*
*Diagnostic requirement.* Example output specifications can be seen in the example AMIP job, including
the output of global time-averaged fields and hourly timeseries from a selection of grid-cells (e.g. flux
tower locations). Some CABLE output uses STASH variables that had already been created for output
from the MOSES land surface scheme (usually from Section 0 or Section 3). Other fields, such as tiled
soil variables, required new STASH variables. Note that tiled soil variables require separate STASH
variables for each soil level. A table of CABLE output and its associated STASH variable is given in
[CableUserGuide/Appendices Appendix E].

Output from the STASH system is in a UM binary format. Conversion to netcdf is possible through
xconv or a convsh script (although timeseries output needs to be handled differently). The ACCESS
land surface modeling team has developed some tools for post-processing and plotting ACCESS output.
Further information is available from [mailto:Lauren.Stevens@csiro.au Lauren.Stevens@csiro.au].
