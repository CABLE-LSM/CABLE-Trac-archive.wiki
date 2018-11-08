
# JaC - JULES and CABLE


This "project" has been referred to as **JaC** (Jack). So dubbed by pundits at the UK Met Office (UKMO). JULES and CABLE. Personally I prefer the acronyn CaJ (Cas-ual). CABLE and JULES. At any rate it refers to a Land Surface "model" which can either be run:

* offline in standalone fashion where atmospheric forcing is provided via file input OR 

* online, providing the surace boundary conditions over land to the UKMO's Global Circulation Model(GCM), the Unified Model (UM)

The model JaC, is envisaged to eventually enable co-opting of various land-surface processes chosen from either the CABLE code or the JULES code. Both of which are complete LSMs in their own right. JULES has always existed as the native LSM within the UM. CABLE has been introduced as an alternative LSM in the UM, featured in CMIP5 (in ACCESS1.3) and scheduled to feature in CMIP6 (in ACCESS-CM2).

Whilst co-opting specific land-surface processes from either the CABLE or JULES might be the long term ambition of the project, the more immediate and achievable goal (albeit still complicated) is to:

Via a simple namelist switch, enable CABLE to be the LSM executed instead of JULES (both standalone and online), whilst using either (standalone) the JULES I/O or (online) the JULES-UM coupling. 

