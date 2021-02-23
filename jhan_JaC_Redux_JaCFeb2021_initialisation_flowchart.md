 # jules()

The program starts at jules() when Jules.exe is executed:

### jules()
....

....

call [init()](https://trac.nci.org.au/trac/cable/wiki/jhan/JaC_Redux/JaCFeb2021subrinit)

...
...

Do timestep=start,end

  call control()

End

....

The [modifications to support calling CABLE initialization](https://code.metoffice.gov.uk/trac/jules/changeset/19317/main/branches/dev/jhansrbinovsky/JAC-5.9_draft3_MOSRS/src/initialisation/standalone/init.F90?old=19297&old_path=main%2Ftrunk%2Fsrc%2Finitialisation%2Fstandalone%2Finit.F90)
