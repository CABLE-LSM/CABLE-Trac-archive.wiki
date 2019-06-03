
cable.nml currently consists of:

   NAMELIST/CABLE/filename, l_casacnp, l_laiFeedbk, l_vcmaxFeedbk, icycle,     &
                  casafile, cable_user, redistrb, wiltParam, satuParam,        &
                  gw_params, fprintf_dir_root, L_cable_fprint,                 &
                  L_cable_Pyfprint, unique_subdir


Going through quickly I think they should be broken down like this. Some deleted here even. Some namelist variables should be moved around. Like Medlyn should be promoted to a model switch instead of a user.

Actually all of the cable_user ones have to be revised. We should make a cable_um_switches.nml as well. I'll look into it more as we go.

Don't worry about the offline ones at all.


## cable_model_switches.nml

l_laiFeedbk

l_vcmaxFeedbk

## casa-cnp.nml

l_casacnp 

icycle     

casafile

## cable_user.nml

cable_user

## cable_params.nml

redistrb 

wiltParam, 

satuParam

gw_params


## cable_offline.nml

filename 

