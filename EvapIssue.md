# Discussion page for reported CABLE deficiency: evaporation / latent heat

This page follows up part of the CABLE deficiencies discussion at the December 2014 CABLE workshop.

Claire Carouge reported: CABLE has an excessive evaporation problem, particularly in LIS/WRF applied to the Australian region. A -10^o^C bias in winter maximum temperatures is associated with the problem. The addition of a groundwater scheme (Mark Decker's work) appears to improve the problem but testing with/without the groundwater scheme at flux sites shows only a small impact. Does the online coupling amplify the response to adding the groundwater scheme?

A LIS/WRF test with the NOAH land model instead of CABLE also showed large temperature biases though not quite as large as CABLE. This could also suggest that LIS/WRF is amplifying a land surface bias, but tests have been done with a variety of boundary layer schemes in WRF.

Ian Harman - comment on turbulence/within-canopy mixing?

Ruth Lorenz reported excessive latent heat flux in ACCESS-CABLE, especially over high vegetation.

![Picture1.jpg, width=800](/EvapIssue/Picture1.jpg, width=800)

Her paper, [Lorenz et al, GMD, 2014](http://www.geosci-model-dev.net/7/545/2014/gmd-7-545-2014.html) reports much lower diurnal temperature range than observed and 
[Kowalczyk et al., AMOJ, 2013](http://www.bom.gov.au/amoj/papers.php?year=2013) also noted a lower diurnal temperature range over Australia for ACCESS1.3 (with CABLE) compared to ACCESS1.0 (with MOSES).

ACCESS does not appear to give the large winter maximum temperature biases seen in LIS/WRF (at least over Australia, some larger biases occur over South America). This figure shows the difference in DJF (left) and JJA (right) maximum temperature compared to Era-Iterim for an ACCESS1.1 simulation (same atmospheric settings as ACCESS1.0 but uses CABLE instead of MOSES).

![Picture2.jpg, width=800](/EvapIssue/Picture2.jpg, width=800)

Vanessa Haverd has not seen any evidence of evaporation / latent heat fluxes in BIOS2-CABLE Australian continent offline simulations. Has the data assimilation element of BIOS2 changed any parameter values that might be relevant to this problem?

Marcus -any comments from a CCAM or higher-res ACCESS perspective?

Ying-Ping - comments, 'known' issue with CABLE?

----

Back to [CableForum](https://github.com/CABLE-LSM/CABLE-Trac-archive/wiki/CableForum)# Attachments

- [Picture1.jpg](file:///g/data/tm70/trac/data/trac/cable/files/attachments//EvapIssue/Picture1.jpg)
- [Picture2.jpg](file:///g/data/tm70/trac/data/trac/cable/files/attachments//EvapIssue/Picture2.jpg)
