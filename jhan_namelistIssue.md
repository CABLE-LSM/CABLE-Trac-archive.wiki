cable.nml currently consists of:

   NAMELIST/CABLE/filename, l_casacnp, l_laiFeedbk, l_vcmaxFeedbk, icycle,     &
                  casafile, cable_user, redistrb, wiltParam, satuParam,        &
                  gw_params, fprintf_dir_root, L_cable_fprint,                 &
                  L_cable_Pyfprint, unique_subdir


Suggested proposal from CABLE committee meeting 6/8/19. Namelist seperation to follow model 

\\
\\
\\

** casa_cnp_model_switches.nml **

   l_casacnp 

   icycle     

   l_laiFeedbk

   l_vcmaxFeedbk


** casa_cnp_input_files.nml **

   casafile


** cable_canopy_model_switches.nml **

   Medlyn


** cable_gw_params.nml **

   gw_params


** cable_offline_files.nml **

   filename 

\\
\\
\\
This the leaves:

   NAMELIST/CABLE/ cable_user, redistrb, wiltParam, satuParam,        &
                  fprintf_dir_root, L_cable_fprint,                 &
                  L_cable_Pyfprint, unique_subdir

\\
\\
\\

Considering all thhe dag stuff to be removed in the standard version then:

   NAMELIST/CABLE/ cable_user, redistrb, wiltParam, satuParam
