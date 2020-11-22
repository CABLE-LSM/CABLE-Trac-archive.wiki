**Progress achieved Updates:**

Ian:

Danny:

Jhan:
```
 [Comparing CABLE-CABLE TO CABLE-JULES](https://accessdev.nci.org.au/p66/jxs599/HaC5.7/CABLE3-JULES_v_CABLE3-offline-Loobos/)
```

**Progress planned Updates:**

Ian:

Danny:

Jhan:
```
Following ["Comparing CABLE-CABLE TO CABLE-JULES"](https://accessdev.nci.org.au/p66/jxs599/HaC5.7/CABLE3-JULES_v_CABLE3-offline-Loobos/) have to update JAC side and CABLE "trunks".

Need to get this into NCI trunk. 

Need to update to JULES-5.9.

```


**Issues for discussion**

There is always going to be a difference between CABLE-CABLE and CABLE-JULES due to the "initialization". i.e. The parameters, prognostics at dt=0, and the conversions and so on. Ultimately we would like to observe the difference between CABLE andJULES due to the different processes assumed in each LSM. To achieve this we have to remove the differences due to initialization of each model. This can be tweaked on a site by site basis. I imagine that in the longer term we make this the default behaviour of the model?
 




