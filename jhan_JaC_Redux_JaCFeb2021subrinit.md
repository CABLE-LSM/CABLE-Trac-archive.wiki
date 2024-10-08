# init() - modifications

call [[init_cable(frac_surft)|jhan_JaC_Redux_JaCFeb2021_init_cable]] (calls 4 other new routines AND uses data from 1)

call [[init_ancillaries( ..., progs_data%snow_surft, ...)|jhan_JaC_Redux_JaCFeb2021_init_ancillaries]]

call  [[init_params()|jhan_JaC_Redux_JaCFeb2021_init_params]]

call init_cable_surface_types() [not shown here- reads namelist]



