# Ancillaries

Ancillaries are initialised by calling init_ancilaries() from init(). 

The subroutine init_ancilaries() is included in [init_ancillaries_mod()](https://code.metoffice.gov.uk/trac/jules/changeset/19312/main/branches/dev/jhansrbinovsky/JAC-5.9_draft3_MOSRS/src/initialisation/standalone/ancillaries/init_ancillaries_mod.F90?contextall=1&old=18580&old_path=%2Fmain%2Ftrunk%2Fsrc%2Finitialisation%2Fstandalone%2Fancillaries%2Finit_ancillaries_mod.F90) where we have removed #include of cable_progs which is done by first allocating memory [ in](https://code.metoffice.gov.uk/trac/jules/changeset/19312/main/branches/dev/jhansrbinovsky/JAC-5.9_draft3_MOSRS/src/initialisation/standalone/ancillaries/init_ancillaries.inc?contextall=1&old=19138&old_path=%2Fmain%2Ftrunk%2Fsrc%2Finitialisation%2Fstandalone%2Fancillaries%2Finit_ancillaries.inc) which is an #included file in the standard init_ancillaries_mod.F90.

