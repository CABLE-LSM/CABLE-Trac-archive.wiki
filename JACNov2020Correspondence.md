I am going to start on 5.9 today. In the first instance I will just get it to work up until the surf_Couple NULL calls. Hopefully the below will help out others. So for everything unto the NULL call we need to copy verbatim the CABLE directories in the first five of those below and make the same handful of changes in control and init. Lets hope it is that easy. :)

This is the JULES directory structure for all source code.
```
params/
util/
io/
control/
initialisation/
science/
science_cable/
```
HAC5.7 does not touch science/. Conversely, science_cable is 100% ours.  In the remaining:
```
params/
util/
io/
control/
initialisation/
```
Everything CABLE is fully contained within */cable/ for */=(params/, util/, io/ )

```
params/cable/
util/cable/
io/cable/
```

In the remaining:
```
control/
initialisation/
```


We have cable/ subdirectories in both


```
control/cable/
initialisation/cable/
```

 HOWEVER there are also modified JULES files in subdirectories: shared/ and standalone in both cases.

Below are links from HAC-5.7 differences against JULES5.7.


[params/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=18726%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FHAC5.7_V_OfflineValidationCABLE3_part2%2Fsrc%2Fparams&old=16994%40main%2Fbranches%2Fdev%2FShare%2FJAC5.7%2Fsrc%2Fparams)

[util/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=18727%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FHAC5.7_V_OfflineValidationCABLE3_part2%2Fsrc%2Futil&old=16994%40main%2Fbranches%2Fdev%2FShare%2FJAC5.7%2Fsrc%2Futil)


[io/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=18726%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FHAC5.7_V_OfflineValidationCABLE3_part2%2Fsrc%2Fio&old=16994%40main%2Fbranches%2Fdev%2FShare%2FJAC5.7%2Fsrc%2Fio)


[control/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=18803%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FHAC5.7_V_OfflineValidationCABLE3_part2%2Fsrc%2Fcontrol&old=16994%40main%2Fbranches%2Fdev%2FShare%2FJAC5.7%2Fsrc%2Fcontrol)


[initialisation/](https://code.metoffice.gov.uk/trac/jules/changeset?reponame=&new=18726%40main%2Fbranches%2Fdev%2Fjhansrbinovsky%2FJaC-5.7%2FHAC5.7_V_OfflineValidationCABLE3_part2%2Fsrc%2Finitialisation&old=16994%40main%2Fbranches%2Fdev%2FShare%2FJAC5.7%2Fsrc%2Finitialisation)

