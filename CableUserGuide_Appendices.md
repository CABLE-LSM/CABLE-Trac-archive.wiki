
# Appendix A: Vegetation types used in example files

```
#!html
<table cellpadding=5 cellspacing=0 style='background-color:#f8f8f8; border-top: 1px solid black; border-bottom: 1px solid black;'>
    <tbody>
    <tr><th>Number</th> <th>Type</th></tr>
    <tr><td>1</td> <td>Evergreen needleleaf</td></tr>
    <tr><td>2</td> <td>Evergreen broadleaf</td></tr>
    <tr><td>3</td> <td>Deciduous needleleaf</td></tr>
    <tr><td>4</td> <td>Deciduous broadleaf</td></tr>
    <tr><td>5</td> <td>Shrub</td></tr>
    <tr><td>6</td> <td>C3 grass</td></tr>
    <tr><td>7</td> <td>C4 grass</td></tr>
    <tr><td>8</td> <td>Tundra</td></tr>
    <tr><td>9</td> <td>Crop (or C3 crop if veg type 10 used)</td></tr>
    <tr><td>10</td> <td>Not used but set aside for C4 crop</td></tr>
    <tr><td>11</td> <td>Wetland (currently saturated grass)</td></tr>
    <tr><td>12</td> <td>Not used</td></tr>
    <tr><td>13</td> <td>Not used</td></tr>
    <tr><td>14</td> <td>Bare ground</td></tr>
    <tr><td>15</td> <td>Not used but set aside for urban</td></tr>
    <tr><td>16</td> <td>Lakes (currently saturated bare ground)</td></tr>
    <tr><td>17</td> <td>Ice</td></tr>
    </tbody>
</table>
```


# Appendix B: CABLE parameters

For offline simulations, parameters in the table below need to be set to represent the site(s)/region(s) 
being simulated. CABLE has “mp” land points/patches and “ms” soil layers. The ranges listed are 
“physically possible” and mostly correspond to the optional checks in the CABLE offline code. 
They are mainly found in def_soil_params.txt and def_veg_params.txt or their latest versions. 
Please note that some of the vegetation parameters are there for historical reasons and are not 
used any more and are therefore absent in the following table. Please check the cable_common.F90 file 
where these parameters are read in.

```
#!html
<table cellpadding=5 cellspacing=0 style='background-color:#f8f8f8; border-top: 1px solid black; border-bottom: 1px solid black;'>
    <tbody>
        <tr>
            <th>Name</th> <th>type</th> <th>dimension</th> <th>units</th> <th>ranges</th> <th> Description </th>
        </tr>
        <tr>
            <td> isoilm </td> <td>int</td> <td>(mp)</td> <td>-</td> <td>1-30</td> <td>Soil type</td>
        </tr>
        <tr>
            <td>clay</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 - 1</td> <td>fraction of soil which is clay</td>
        </tr>
        <tr>
            <td>sand</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 - 1</td> <td>fraction of soil which is sand</td>
        </tr>
        <tr>
            <td>silt</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 - 1</td> <td>fraction of soil which is silt</td>
        </tr>
        <tr>
            <td>zse</td> <td>real</td> <td>(mp,ms)</td> <td>m</td> <td> </td> <td>currently fixed thickness of each soil layer</td> 
        </tr>
        <tr>
            <td>froot</td> <td>real</td> <td>(mp,ms)</td> <td>-</td> <td>0 - 1</td> <td>fraction of root in each soil layer</td> 
        </tr>
        <tr>
            <td>betaroot</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 - 1</td> <td>beta parameter (Jackson et al. 1996) to calc. froot</td> 
        </tr>
        <tr>
            <td>albsoil</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0.0 – 0.9</td> <td>snow free shortwave soil reflectance (fraction)</td> 
        </tr>
        <tr>
            <td>bch</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>2 - 15</td> <td>parameter b in Campbell equation</td> 
        </tr>
        <tr>
            <td>css</td> <td>real</td> <td>(mp)</td> <td>J/kg/K</td> <td>700 - 2200</td> <td>soil specific heat capacity</td> 
        </tr>
        <tr>
            <td>hyds</td> <td>real</td> <td>(mp)</td> <td>m/s</td> <td>5e-7 - 8.5e-4</td> <td>hydraulic conductivity @ saturation</td> 
        </tr>
        <tr>
            <td>rhosoil</td> <td>real</td> <td>(mp)</td> <td>kg/m3</td> <td>300 - 3000</td> <td>soil bulk density</td> 
        </tr>
        <tr>
            <td>sfc</td> <td>real</td> <td>(mp)</td> <td>m3/m3</td> <td>0.1 – 0.5</td> <td>vol H2O @ field capacity</td>
        </tr>
        <tr>
            <td>ssat</td> <td>real</td> <td>(mp)</td> <td>m3/m3</td> <td>0.35 - 0.5</td> <td>vol H2O @ saturation</td>
        </tr>
        <tr>
            <td>sucs</td> <td>real</td> <td>(mp)</td> <td>m</td> <td>-0.8 - -0.03</td> <td>suction at saturation</td>
        </tr>
        <tr>
            <td>swilt</td> <td>real</td> <td>(mp)</td> <td>m3/m3</td> <td>0.05 - 0.4</td> <td>vol H2O @ wilting</td>
        </tr>
        <tr>
            <td>iveg</td> <td>int</td> <td>(mp)</td> <td>-</td> <td>1- 30</td> <td>Vegetation type</td>
        </tr>
        <tr>
            <td>meth</td> <td>int</td> <td>(mp)</td> <td>-</td> <td> </td> <td>currently fixed method for calculation of canopy fluxes and temp</td> 
        </tr>
        <tr>
            <td>canst1</td> <td>real</td> <td>(mp)</td> <td>mm/LAI</td> <td>0.05 - 0.15</td> <td>max intercepted water by canopy</td> 
        </tr>
        <tr>
            <td>dleaf</td> <td>real</td> <td>(mp)</td> <td>m</td> <td>0.005 - 0.4</td> <td>characteristic length of leaf, calculated from leaf width and length</td> 
        </tr>
        <tr>
            <td>ejmax</td> <td>real</td> <td>(mp)</td> <td>mol/m2/s</td> <td>1e-5 - 3e-4</td> <td>max pot. electron transport rate top leaf, currently double the assigned value of vcmax</td> 
        </tr>
        <tr>
            <td>frac4</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 - 1</td> <td>fraction of c4 plants</td> 
        </tr>
        <tr>
            <td>hc</td> <td>real</td> <td>(mp)</td> <td>m</td> <td>0 - 100</td> <td>height of canopy</td> 
        </tr>
        <tr>
            <td>rholeaf (refl)</td> <td>real</td> <td>(mp,3)</td> <td>-</td> <td>0.0 – 0.5</td> <td>leaf reflectance</td> 
        </tr>
        <tr>
            <td>tauleaf (taul)</td> <td>real</td> <td>(mp,3)</td> <td>-</td> <td>0.0 – 0.3</td> <td>leaf transmittance</td> 
        </tr>
        <tr>
            <td>shelrb</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>1 – 3</td> <td>sheltering factor</td> 
        </tr>
        <tr>
            <td>vbeta</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>1 - 20</td> <td>stomatal sensitivity to soil water</td> 
        </tr>
        <tr>
            <td>extkn</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 - 10</td> <td>extinction coefficient for vertical profile of N</td> 
        </tr>
        <tr>
            <td>vcmax</td> <td>real</td> <td>(mp)</td> <td>mol/m2/s</td> <td>1e-5 - 3e-4</td> <td>maximum RuBP carboxylation rate top leaf</td> 
        </tr>
        <tr>
            <td>xfang</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>-1.0 - 0.5</td> <td>leaf angle parameter</td> 
        </tr>
        <tr>
            <td>ratecp</td> <td>real</td> <td>(mp,3)</td> <td>1/year</td> <td>0.01 – 3</td> <td>plant carbon pool rate constant</td> 
        </tr>
        <tr>
            <td>ratecs</td> <td>real</td> <td>(mp,2)</td> <td>1/year</td> <td>0.01 – 3</td> <td>soil carbon pool rate constant</td> 
        </tr>
        <tr>
            <td>rp20</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 -10</td> <td>plant respiration scaler</td> 
        </tr>
        <tr>
            <td>rpcoef</td> <td>real</td> <td>(mp)</td> <td>1/C</td> <td>0.05-1.5</td> <td>temperature coef for non-leaf plant respiration</td> 
        </tr>
        <tr>
            <td>rs20/vegcf</td> <td>real</td> <td>(mp)</td> <td>-</td> <td>0 -10</td> <td>can be used [soil respiration scaler]</td> 
        </tr>
        <tr>
            <td>za</td> <td>real</td> <td>(mp)</td> <td>m</td> <td>1-150</td> <td>reference height/measurement height/lowest level of atmospheric model</td> 
        </tr>
    </tbody>
</table>
```


# Appendix C: Variables to be initialized

The following variables are initialized at the start of running CABLE offline, mostly
within cable_init_module. The list is especially useful when coupling CABLE to another
host model.

```
#!html
<table cellpadding=5 cellspacing=0 style='background-color:#f8f8f8; border-top: 1px solid black; border-bottom: 1px solid black;'>
    <tbody>
    <tr><td>canopy%cansto</td> <td>canopy water storage (mm or kg/m2)</td></tr>
    <tr><td>ssnow%ssdnn</td> <td>overall snow density (kg/m3)</td></tr>
    <tr><td>ssnow%snowd</td> <td>snow liquid water equivalent depth (mm or kg/m2)</td></tr>
    <tr><td>ssnow%snage</td> <td>snow age</td></tr>
    <tr><td>ssnow%isflag</td> <td>snow layer scheme flag (0 = no or little snow, 1=snow)</td></tr>
    <tr><td>ssnow%wbice</td> <td>soil ice - dimension (mp,6)</td></tr>
    <tr><td>ssnow%tggsn</td> <td>snow temperature per layer (K) – dimension (mp,3); 3 soil layers</td></tr>
    <tr><td>ssnow%ssdn</td> <td>snow density per layer (kg/m3) – dimension (mp,3)</td></tr>
    <tr><td>ssnow%smass</td> <td>snow mass per layer (kg/m2) – dimension (mp,3)</td></tr>
    <tr><td>ssnow%runoff</td> <td>runoff total = subsurface + surface runoff</td></tr>
    <tr><td>ssnow%rnof1</td> <td>surface runoff (mm/timestepsize)</td></tr>
    <tr><td>ssnow%rnof2</td> <td>deep drainage (mm/timestepsize)</td></tr>
    <tr><td>ssnow%rtsoil</td> <td>turbulent resistance for soil</td></tr>
    <tr><td>canopy%ga</td> <td>ground heat flux (W/m2)</td></tr>
    <tr><td>canopy%dgdtg</td> <td>derivative of ground heat flux wrt soil temp</td></tr>
    <tr><td>ssnow%albsoilsn</td> <td>albedo of soil+snow – dimension (mp,3); 3 radiation bands</td></tr>
    <tr><td>ssnow%wb</td> <td>soil moisture – dimension (mp,6)</td></tr>
    <tr><td>ssnow%tgg</td> <td>soil temperature – dimension (mp,6)</td></tr>
    </tbody>
</table>
```

and the following cumulative variables need to be initialised at 0.0:

```
#!html
<table cellpadding=5 cellspacing=0 style='background-color:#f8f8f8; border-top: 1px solid black; border-bottom: 1px solid black;'>
    <tbody>
    <tr><td>Type sum_flux%</td> <td>sumpn, sumrp, sumrpw , sumrpr, sumrs, sumrd, dsumpn, dsumrp, dsumrd.</td></tr>
    <tr><td>Type bal%</td> <td>:precip_tot, rnoff_tot, evap_tot, wbal_tot, ebal_tot, drybal, wetbal</td></tr>
    </tbody>
</table>
```


# Appendix D: Output data available for offline simulations

Output from CABLE can be requested for groups of fields (as listed below) or
individually by setting the *output%* variables in *cable.nml*. For example SWdown will be
output if either *output%met=.true.* or *output%SWdown=.true.*.


**output%met**
 * SWdown (Downward shortwave – W/m2),
 * LWdown (Downward longwave – W/m2),
 * Rainf (rainfall - mm/s),
 * Tair (Air temperature - K),
 * Qair (spec humidity - kg/kg),
 * Wind (wind speed - m/s),
 * Psurf (surface pressuter - hPa),
 * CO2air (CO2 concentration in atmosphere - ppmv)

**output%flux**
 * Qle (latent heat – W/m2),
 * Qh (sensible heat – W/m2),
 * Qg (ground heat – W/m2),
 * Qs (surface runoff – mm/s),
 * Qsb (subsurface runoff – mm/s),
 * Evap (total evapotranspiration – mm/s),
 * Ecanop (Wet canopy evaporation – mm/s),
 * Tveg (Vegetation transpiration – mm/s),
 * ESoil (Evaporation from soil – mm/s),
 * HVeg (Sensible heat from vegetation – W/m2),
 * HSoil (Sensible heat from soil – W/m2),
 * NEE (net ecosystem exchange of CO2 - μmol/m 2/s)

**output%soil**
 * SoilMoist (average soil moisture per layer – kg/m2 ),
 * SoilTemp (average soil temperature per layer – K),
 * BaresoilT (bare soil temperature – K),
 * ESoil (Evaporation from soil – mm/s),
 * HSoil (Sensible heat from soil – W/m2)

**output%snow**
 * SWE (soil water equivalent – mm or kg/m2),
 * SnowT (snow surface temperature – K),
 * SnowDepth (snow depth - m)

**output%radiation**
 * SWnet (Net absorbed shortwave radiation – W/m2),
 * LWnet (Net absorbed longwave radiation – W/m2),
 * Rnet (Net absorbed radiation – W/m2),
 * Albedo,
 * RadT (surface radiative temperature - K)

**output%veg**
 * VegT(average vegetation temperature – K),
 * CanopInt (canopy water storage – mm),
 * LAI (leaf area index),
 * Ecanop (Wet canopy evaporation – mm/s),
 * Tveg (Vegetation transpiration – mm/s),
 * HVeg (Sensible heat from vegetation – W/m2 )

**output%balances**
 * Ebal (Cumulative energy balance – W/m2)
 * Wbal (Cumulative water balance – mm)

**output%carbon**
 * NEE (Net Ecosystem Exchange of CO2 – μmol/m2/s),
 * GPP (Gross Primary Production of CO2 – μmol/m2/s),
 * NPP (Net Primary Production of CO2 – μmol/m2/s),
 * AutoResp (plant respiration – μmol/m2/s),
 * HeteroResp (soil respiration – μmol/m2/s)

**output%params**
 * All CABLE input soil and vegetation parameters


# Appendix E: STASH variables used by CABLE

This table lists (in the grey shaded area) the new STASH variables defined for CABLE
through the Stashmaster file:accesscollab:~access/umui_jobs/userstash/cable.stash.

These are soil and snow variables which are defined for both layers and tiles. To
accommodate the tile dimension, each layer is allocated a separate stash item. Layer
numbers increase away from the surface (into the soil or up through the snow layers).

Other listed variables are those already defined for MOSES that CABLE co-opts. Note
that the description used in STASH may not always be an accurate description of the
CABLE variable that is being output to that STASH number. Some variables have listings
in the ‘Prognostic’ section 0 and the ‘Boundary Layer’ section 3 or ‘Hydrology’ section 8.

Some carbon variables are output for all tiles from CABLE (where MOSES only output for
vegetated tiles). The stashmaster files sresp.stash and gpp.stash are required for this
reason.

Notes(Shaoxiu Ma 4/12/2015): The output variable (SNOW MEAN DENSITY ON TILES) in ACCESS1.4 was moved to section:3, item:831 from section:3,171 in ACCESS1.3. 
For more details,Please check this file "~access/umui_jobs/userstash/access1.4/cable_800_new.stash".  

Peter Vorhalik notes: the inconsistency between STASH-3430 and STASH-3465 given that, on the face of it, these appear to represent the same quantity (one on tiles, the other on grid cells) and might lead to some confusion 

```
#!html
<table cellpadding=5 cellspacing=0 style='background-color:#f8f8f8; border-top: 1px solid black; border-bottom: 1px solid black;'>
    <tbody>
    <tr>
        <th colspan="2">Section &amp; Item</th> <th colspan="2">Section &amp; Item</th> <th>STASH Description</th> <th>CABLE Variable</th> <th>STASH Name</th>
    </tr>
    <tr>
        <td>0</td> <td>301-306</td> <td>3</td> <td>141-146</td> <td>SOIL LAYER 1-6 TEMP ON TILES</td> <td>ssnow%tgg</td> <td>temp_5 to temp_10</td>
    </tr>
    <tr>
        <td>0</td> <td>307-312</td> <td>3</td> <td>147-152</td> <td>SOIL MOISTURE LAYER 1-6 (ON TILES)</td> <td>ssnow%wb</td> <td>temp_11 to temp_16</td>
    </tr>
    <tr>
        <td>0</td> <td>313-318</td> <td>3</td> <td>153-158</td> <td>FROZEN SOIL MOIST FRAC LYR 1-6 (TILES)</td> <td>ssnow%wbice</td> <td>temp_17 to temp_22</td>
    </tr>
    <tr>
        <td>0</td> <td>323-325</td> <td>3</td> <td>165-167</td> <td>SNOW TEMPERATURE LAYER 1-3 (ON TILES)</td> <td>ssnow%tggsn</td> <td>temp_29 to temp_31</td>
    </tr>
    <tr>
        <td>0</td> <td>326-328</td> <td>3</td> <td>168-170</td> <td>SNOW DENSITY LAYER 1-3 (ON TILES)</td> <td>ssnow%ssdn</td> <td>temp_32 to temp_34</td>
    </tr>
    <tr>
        <td>0</td> <td>329</td> <td>3</td> <td>171</td> <td>SNOW MEAN DENSITY (ON TILES)</td> <td>ssnow%ssdnn</td> <td>temp_35</td>
    </tr>
    <tr>
        <td>0</td> <td>330</td> <td>3</td> <td>172</td> <td>SNOW AGE (ON TILES)</td> <td>ssnow%snage</td> <td>temp_36</td>
    </tr>
    <tr>
        <td>0</td> <td>331</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>FLAG FOR 3 LEVEL SNOW SCHEME (ON TILES)</td> <td>ssnow%isflag</td>
    </tr>
    <tr>
        <td>0</td> <td>332-334</td> <td>3</td> <td>159-161</td> <td>SNOW DEPTH LAYER 1-3 (ON TILES)</td> <td>ssnow%sdepth</td> <td>temp_23 to temp_25</td>
    </tr>
    <tr>
        <td>0</td> <td>335-337</td> <td>3</td> <td>162-164</td> <td>SNOW MASS LAYER 1-3 (ON TILES)</td> <td>ssnow%smass</td> <td>temp_26 to temp_28</td>
    </tr>
    <tr>
        <td>0</td> <td>24</td> <td>3</td> <td>24</td> <td>Surface Temperature After Timestep</td> <td>rad%trad</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>canopy%wetfac_cs,</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>canopy%fwet,</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>51</td> <td>Combined Resistance to Evap</td> <td>rad%transd</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>217</td> <td>Surface Heat Flux W/m2</td> <td>canopy%fh</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>229</td> <td>Evap from Soil Surf - Amount kg/m2/TS</td> <td>canopy%fes</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>234</td> <td>Surface Latent Heat Flux W/m2</td> <td>canopy%fe</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>236</td> <td>Temperature at 1.5m</td> <td>canopy%tscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>237</td> <td>Specific Humidity at 1.5m</td> <td>canopy%qscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>238</td> <td>Deep Soil Temperature after B.Layer</td> <td>ssnow%tgg</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>254</td> <td>TL at 1.5m</td> <td>canopy%tscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>255</td> <td>QT at 1.5m</td> <td>canopy%qscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>258</td> <td>Surface Snowmelt Heat Flux W/m2</td> <td>ssnow%smelt</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>259</td> <td>Canopy Conductance m/s</td> <td>canopy%gswx_T</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>261</td> <td>Gross Primary Productivity kg C/m2/s</td> <td>canopy%fpn + canopy%frday 1</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>262</td> <td>Net Primary Productivity kg C/m2/s</td> <td>canopy%fnpp</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>263</td> <td>Plant Respiration kg/m2/s</td> <td>canopy%frp</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>287</td> <td>Canopy Evaporation on Tiles</td> <td>canopy%fev</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>Transpiration+Soil Evp on Tiles</td> <td>&nbsp;</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>288</td> <td>but currently just soil evaporation</td> <td>canopy%fes</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>289</td> <td>Gross Primary Productivity on Tiles</td> <td>canopy%fpn + canopy%frday 1</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>290</td> <td>Surface Sensible Heat flux on Tiles</td> <td>canopy%fh</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>291</td> <td>Net Primary Productivity on Tiles</td> <td>canopy%fnpp</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>292</td> <td>Plant Respiration on Tiles</td> <td>canopy%frp</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>293</td> <td>Soil Respiration kg C/m2/s</td> <td>canopy%frs</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>296</td> <td>Evap from Soil Surf: rate kg/m2/s</td> <td>canopy%fes</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>297</td> <td>Evap from Canopy: rate kg/m2/s</td> <td>canopy%fev</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>314</td> <td>Surface Net Radiation on Tiles</td> <td>canopy%rnet</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>316</td> <td>Surface Temp on Tiles</td> <td>rad%trad</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>321</td> <td>Canopy Water on Tiles kg/m2</td> <td>canopy%cansto</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>324</td> <td>Roughness Length on Tiles (m)</td> <td>rough%z0m</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>&nbsp;</td> <td>Leaf turnover rate on pfts</td> <td>&nbsp;</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>325</td> <td>but used for Leaf Respiration on Tiles</td> <td>canopy%frday</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>326</td> <td>CO2 land surface flux*</td> <td>canopy%fnee</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>328</td> <td>1.5m Temperature over Tiles</td> <td>canopy%tscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>329</td> <td>1.5m Specific Humidity over Tiles</td> <td>canopy%qscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>330</td> <td>Surface Latent Heat Flux on Tiles</td> <td>canopy%fe</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>333</td> <td>Grid Box Average Surf Net Rad</td> <td>canopy%rnet</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>334</td> <td>Land Mean Potential Evaporation</td> <td>canopy%epot</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>335</td> <td>Potential Evaporation on Tiles</td> <td>canopy%epot</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>337</td> <td>Land HT Flux from Surf to Deep Lev 1</td> <td>canopy%ga</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>341</td> <td>Land Mean Temperature at 1.5m</td> <td>canopy%tscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>342</td> <td>Land Mean Specific Humidity at 1.5m</td> <td>canopy%qscrn</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>3</td> <td>430</td> <td>Dust Friction Velocity (U*) on Tiles</td> <td>canopy%us</td>
    </tr>
    <tr>
        <td>0</td> <td>23</td> <td>8</td> <td>23</td> <td>Snow Mass after Hydrology kg/m2</td> <td>ssnow%snowd</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>201</td> <td>Land Snow Melt Amount kg/m2/ts</td> <td>ssnow%smelt</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>202</td> <td>Land Snow Melt Heat Flux w/m2</td> <td>ssnow%smelt</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>204</td> <td>Sfc Runoff Amount: Land Mean kg/m2/ts</td> <td>ssnow%rnof1</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>205</td> <td>Sub-Sfc Runoff Amt:Land Mn kg/m2/ts</td> <td>ssnow%rnof2</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>209</td> <td>Canopy Water Content</td> <td>canopy%cansto</td> <td>field271</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>223</td> <td>Soil Moisture Content in a Layer</td> <td>ssnow%wb</td> <td>sm</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>225</td> <td>Deep Soil Temp after Hydrology degk</td> <td>ssnow%tgg</td> <td>soiltemp</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>229</td> <td>Unfrozen Soil Moisture Fraction</td> <td>ssnow%wb-ssnow%wbice</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>230</td> <td>Frozen Soil Moisture Fraction</td> <td>ssnow%wbice</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>231</td> <td>Land Snow Melt kg/m2/s</td> <td>ssnow%smelt</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>233</td> <td>Canopy Throughfall Rate kg/m2/s</td> <td>caopy%through</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>234</td> <td>Surface Runoff Rate kg/m2/s</td> <td>ssnow%rnof1</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>235</td> <td>Sub-Surface Runoff Rate kg/m2/s</td> <td>ssnow%rnof2</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>236</td> <td>Snow Amount on Tiles kg/m2</td> <td>ssnow%snowd</td>
    </tr>
    <tr>
        <td>&nbsp;</td> <td>&nbsp;</td> <td>8</td> <td>237</td> <td>Snow Melt Rate on Tiles kg/m2/s</td> <td>ssnow%smelt</td>
    </tr>
    </tbody>
</table>
```

1: If namelist variable LEAF_RESPIRATION=’on’ only canopy%fpn is written into the GPP
variables

== ACCESS-ESM1.5 STASH variables
The previous table is for older version of ACCESS. ACCESS-ESM1.5 has some tile-based variables listed as UNKNOWN VARIABLE in the NetCDF output. These are section 3 items 8?? and contain the new CASA-CNP variables, among other things. They are listed here for future reference.
```
#!html
<table cellpadding=5 cellspacing=0 style='background-color:#f8f8f8; border-top: 1px solid black; border-bottom: 1px solid black;'>
<thead>
  <tr>
    <th class="tg-lboi">ACCESS .nc Variable Name</th>
    <th class="tg-lboi">Section</th>
    <th class="tg-lboi">Item</th>
    <th class="tg-lboi">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-lboi">fld_s03i801</td>
    <td class="tg-lboi">3</td>
    <td class="tg-lboi">801</td>
    <td class="tg-lboi">SOIL LAYER 1 TEMPERATURE ON TILES</td>
  </tr>
  <tr>
    <td class="tg-lboi">fld_s03i802</td>
    <td class="tg-lboi">3</td>
    <td class="tg-lboi">802</td>
    <td class="tg-lboi">SOIL LAYER 2 TEMPERATURE ON TILES</td>
  </tr>
  <tr>
    <td class="tg-lboi">fld_s03i803</td>
    <td class="tg-lboi">3</td>
    <td class="tg-lboi">803</td>
    <td class="tg-lboi">SOIL LAYER 3 TEMPERATURE ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i804</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">804</td>
    <td class="tg-cly1">SOIL LAYER 4 TEMPERATURE ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i805</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">805</td>
    <td class="tg-cly1">SOIL LAYER 5 TEMPERATURE ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i806</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">806</td>
    <td class="tg-cly1">SOIL LAYER 6 TEMPERATURE ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i807</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">807</td>
    <td class="tg-cly1">SOIL MOISTURE LAYER 1 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i808</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">808</td>
    <td class="tg-cly1">SOIL MOISTURE LAYER 2 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i809</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">809</td>
    <td class="tg-cly1">SOIL MOISTURE LAYER 3 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i810</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">810</td>
    <td class="tg-cly1">SOIL MOISTURE LAYER 4 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i811</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">811</td>
    <td class="tg-cly1">SOIL MOISTURE LAYER 5 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i812</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">812</td>
    <td class="tg-cly1">SOIL MOISTURE LAYER 6 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i813</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">813</td>
    <td class="tg-cly1">FROZEN SOIL MOIST FRAC LYR 1 (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i814</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">814</td>
    <td class="tg-cly1">FROZEN SOIL MOIST FRAC LYR 2 (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i815</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">815</td>
    <td class="tg-cly1">FROZEN SOIL MOIST FRAC LYR 3 (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i816</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">816</td>
    <td class="tg-cly1">FROZEN SOIL MOIST FRAC LYR 4 (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i817</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">817</td>
    <td class="tg-cly1">FROZEN SOIL MOIST FRAC LYR 5 (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i818</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">818</td>
    <td class="tg-cly1">FROZEN SOIL MOIST FRAC LYR 6 (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i819</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">819</td>
    <td class="tg-cly1">SNOW DEPTH LAYER 1 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i820</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">820</td>
    <td class="tg-cly1">SNOW DEPTH LAYER 2 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i821</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">821</td>
    <td class="tg-cly1">SNOW DEPTH LAYER 3 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i822</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">822</td>
    <td class="tg-cly1">SNOW MASS LAYER 1 (ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i823</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">823</td>
    <td class="tg-cly1">SNOW MASS LAYER 2 (ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i824</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">824</td>
    <td class="tg-cly1">SNOW MASS LAYER 3 (ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i825</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">825</td>
    <td class="tg-cly1">SNOW TEMPERATURE LAYER 1 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i826</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">826</td>
    <td class="tg-cly1">SNOW TEMPERATURE LAYER 2 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i827</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">827</td>
    <td class="tg-cly1">SNOW TEMPERATURE LAYER 3 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i828</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">828</td>
    <td class="tg-cly1">SNOW DENSITY LAYER 1 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i829</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">829</td>
    <td class="tg-cly1">SNOW DENSITY LAYER 2 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i830</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">830</td>
    <td class="tg-cly1">SNOW DENSITY LAYER 3 (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i831</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">831</td>
    <td class="tg-cly1">SNOW MEAN DENSITY (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i832</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">832</td>
    <td class="tg-cly1">SNOW AGE (ON TILES)</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i835</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">835</td>
    <td class="tg-cly1">PREVIOUS YEAR SURF FRACTIONS (TILES)</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i851</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">851</td>
    <td class="tg-cly1">CARBON POOL LABILE ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i852</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">852</td>
    <td class="tg-cly1">CARBON POOL PLANT - LEAF ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i853</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">853</td>
    <td class="tg-cly1">CARBON POOL PLANT - WOOD ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i854</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">854</td>
    <td class="tg-cly1">CARBON POOL PLANT - ROOT ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i855</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">855</td>
    <td class="tg-cly1">CARBON POOL LITTER - METB ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i856</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">856</td>
    <td class="tg-cly1">CARBON POOL LITTER - STR ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i857</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">857</td>
    <td class="tg-cly1">CARBON POOL LITTER - CWD ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i858</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">858</td>
    <td class="tg-cly1">CARBON POOL SOIL - MIC ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i859</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">859</td>
    <td class="tg-cly1">CARBON POOL SOIL - SLOW ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i860</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">860</td>
    <td class="tg-cly1">CARBON POOL SOIL - PASS ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i861</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">861</td>
    <td class="tg-cly1">NITROGEN POOL PLANT - LEAF ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i862</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">862</td>
    <td class="tg-cly1">NITROGEN POOL PLANT - WOOD ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i863</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">863</td>
    <td class="tg-cly1">NITROGEN POOL PLANT - ROOT ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i864</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">864</td>
    <td class="tg-cly1">NITROGEN POOL LITTER - METB ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i865</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">865</td>
    <td class="tg-cly1">NITROGEN POOL LITTER - STR ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i866</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">866</td>
    <td class="tg-cly1">NITROGEN POOL LITTER - CWD ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i867</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">867</td>
    <td class="tg-cly1">NITROGEN POOL SOIL - MIC ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i868</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">868</td>
    <td class="tg-cly1">NITROGEN POOL SOIL - SLOW ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i869</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">869</td>
    <td class="tg-cly1">NITROGEN POOL SOIL - PASS ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i870</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">870</td>
    <td class="tg-cly1">NITROGEN POOL SOIL MINIMUM (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i871</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">871</td>
    <td class="tg-cly1">PHOSPHORUS POOL PLANT - LEAF (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i872</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">872</td>
    <td class="tg-cly1">PHOSPHORUS POOL PLANT - WOOD (TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i873</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">873</td>
    <td class="tg-cly1">PHOSPHORUS POOL PLANT - ROOT (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i874</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">874</td>
    <td class="tg-cly1">PHOSPHORUS POOL LITTER- METB (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i875</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">875</td>
    <td class="tg-cly1">PHOSPHORUS POOL LITTER - STR (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i876</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">876</td>
    <td class="tg-cly1">PHOSPHORUS POOL LITTER - CWD (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i877</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">877</td>
    <td class="tg-cly1">PHOSPHORUS POOL SOIL - MIC (TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i878</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">878</td>
    <td class="tg-cly1">PHOSPHORUS POOL SOIL - SLOW (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i879</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">879</td>
    <td class="tg-cly1">PHOSPHORUS POOL SOIL - PASS (TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i880</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">880</td>
    <td class="tg-cly1">PHOSPHORUS POOL SOIL LABILE (TILES)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i881</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">881</td>
    <td class="tg-cly1">PHOSPHORUS POOL SOIL SORB ON TILES</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i882</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">882</td>
    <td class="tg-cly1">PHOSPHORUS POOL SOIL OCC ON TILES</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i884</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">884</td>
    <td class="tg-cly1">NITROGEN DEPOSITION</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i885</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">885</td>
    <td class="tg-cly1">NITROGEN FIXATION</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i893</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">893</td>
    <td class="tg-cly1">LEAF AREA INDEX (CASA-CNP GLAI)</td>
  </tr>
  <tr>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i895</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">895</td>
    <td class="tg-cly1">WOOD FLUX CARBON&nbsp;&nbsp;&nbsp;&nbsp;(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i896</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">896</td>
    <td class="tg-cly1">WOOD FLUX NITROGEN&nbsp;&nbsp;&nbsp;&nbsp;(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i897</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">897</td>
    <td class="tg-cly1">WOOD FLUX PHOSPHOR&nbsp;&nbsp;&nbsp;&nbsp;(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i898</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">898</td>
    <td class="tg-cly1">WOOD HARVEST CARBON1(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i899</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">899</td>
    <td class="tg-cly1">WOOD HARVEST CARBON2(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i900</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">900</td>
    <td class="tg-cly1">WOOD HARVEST CARBON3(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i901</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">901</td>
    <td class="tg-cly1">WOOD HARVEST NITROG1(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i902</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">902</td>
    <td class="tg-cly1">WOOD HARVEST NITROG2(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i903</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">903</td>
    <td class="tg-cly1">WOOD HARVEST NITROG3(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i904</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">904</td>
    <td class="tg-cly1">WOOD HARVEST PHOSPH1(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i905</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">905</td>
    <td class="tg-cly1">WOOD HARVEST PHOSPH2(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i906</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">906</td>
    <td class="tg-cly1">WOOD HARVEST PHOSPH3(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i907</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">907</td>
    <td class="tg-cly1">WOOD RESPIRA CARBON1(CASA-CNP</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i908</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">908</td>
    <td class="tg-cly1">WOOD RESPIRA CARBON2(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i909</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">909</td>
    <td class="tg-cly1">WOOD RESPIRA CARBON3(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i910</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">910</td>
    <td class="tg-cly1">WOOD RESPIRA NITROG1(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i911</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">911</td>
    <td class="tg-cly1">WOOD RESPIRA NITROG2(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i912</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">912</td>
    <td class="tg-cly1">WOOD RESPIRA NITROG2(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i913</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">913</td>
    <td class="tg-cly1">WOOD RESPIRA PHOSPH1(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i914</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">914</td>
    <td class="tg-cly1">WOOD RESPIRA PHOSPH2(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i915</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">915</td>
    <td class="tg-cly1">WOOD RESPIRA PHOSPH3(CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i916</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">916</td>
    <td class="tg-cly1">THIN RATIO FOR FOREST (CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i917</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">917</td>
    <td class="tg-cly1">NITROGEN NET RELEASE (CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i918</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">918</td>
    <td class="tg-cly1">NITROGEN LEACHING (CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i919</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">919</td>
    <td class="tg-cly1">NITROGEN UPTAKE (CASA-CNP)</td>
  </tr>
  <tr>
    <td class="tg-cly1">fld_s03i920</td>
    <td class="tg-cly1">3</td>
    <td class="tg-cly1">920</td>
    <td class="tg-cly1">NITROGEN LOSS (CASA-CNP)</td>
  </tr>
</tbody>
</table>
```

# Appendix F: Example netcdf header of meteorological forcing file with land compression

```
dimensions:
    tstep = UNLIMITED ; // (1461 currently)
    land = 15238 ;
    y = 180 ;
    x = 360 ;
variables:
    float SWdown(tstep, land) ;
        SWdown:axis = "TYX" ;
        SWdown:units = "W/m^2" ;
        SWdown:long_name="Surface incident shortwave radiation" ;
        SWdown:associate = "time (nav_lat nav_lon)" ;
        SWdown:missing_value = 1.e+20f ;
    int land(land) ;
        land:compress = "y x" ;
    float nav_lat(y, x) ;
        nav_lat:units = "degrees_north" ;
        nav_lat:valid_min = -90.f ;
        nav_lat:valid_max = 90.f ;
        nav_lat:long_name = "Latitude" ;
    float nav_lon(y, x) ;
        nav_lon:units = "degrees_east" ;
        nav_lon:valid_min = -180.f ;
        nav_lon:valid_max = 180.f ;
        nav_lon:long_name = "Longitude" ;
    float time(tstep) ;
        time:units = "seconds since 1949-01-01 00:00:00" ;
        time:title = "Time" ;
        time:long_name = "Time axis" ;
        time:time_origin = " 1949-JAN-01 00:00:00" ;
```


Most of the variables will be structured as SWdown is above. The relationship between
“land” and “x” and “y” inside the CABLE netcdf driver is:

```
y = INT((landGrid(j)-1)/xdimsize)
x = landGrid(j) - y * xdimsize
y=y+1
```
