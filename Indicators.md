# Introduction

This project is focused on developing baseline indicators and related maps for several Cities4Forests cities. Selected indicators are in five themes related to urban greenspaces and trees: 
- Health - heat (GRE-1)
- Health - air quality (GRE-2)
- Greenspace access (GRE-3)
- Flooding (GRE-4)
- Climate change mitigation (GRE-5)


## Indicators status and notebooks

| Indicator core code | Indicator name | Related indicators | Status | Notebook |
| ----- | ----- |----- |----- | ----- |
| [GRE-1.1](#gre-11-extreme-heat-hazard) | Expected extreme heat event hazard (expected days above 35C in 2050) and trend |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-heat_hazard.ipynb)|
| [GRE-1.2](#gre-12-land-surface-temperature) | % built land with high (3C+ above built mean) land surface temperature during hot season |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-LSTbyLULC.ipynb)|
| [GRE-1.3](#gre-13-surface-reflectivity) | % built land with low (below 0.2 albedo) surface reflectivity |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-AlbedobyLULC.ipynb)|
| [GRE-1.4](#gre-14-tree-cover) | % built land without tree cover | SDG 15.1.1, SICB-11 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-TreeCoverbyLULC.ipynb)|
| [GRE-3.1](#gre-31-open-space-for-public-use) | % built-up area that is open space for public use | SDG 11.7.1 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-BuiltupOpenSpace.ipynb)|
| [GRE-3.2](#gre-32-access-to-public-open-space) | % population with access to public open space within walking distance (400m) |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-PopwOpenSpace%2BTreeCover.ipynb)|
| [GRE-3.3](#gre-33-access-to-tree-cover) | % population with threshold level (10%+) of tree cover within walking distance (400m) |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-PopwOpenSpace%2BTreeCover.ipynb)|
| [GRE-4.2](#gre-42-extreme-precipitation-hazard) | Expected extreme precipitation event hazard (expected maximum mm precipitation in one day in 2050) and trend |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-precip_hazard.ipynb)|
| [GRE-4.5](#gre-45-vegetation-and-water-cover) | Trends (significant loss or gain) of vegetation and water cover | SDG 6.6.1 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-NDVI-NDWI_trends.ipynb)|


# Indicator definition, importance and methods 

## GRE-1.1: Extreme heat hazard 
### Definition 
Expected extreme heat event hazard (expected days above 35C in 2050) and trend (% change in number of days meeting 35C threshold between 2020 and 2050)

### Importance
Understanding the hazard presented by extreme heat and the likely future change of that hazard can inform the importance of planning for an extreme heat event and investing in infrastructure--like trees--that can help mitigate its impacts. 

### Methods
This indicator uses data from the [NEX-GDDP climate projections](https://developers.google.com/earth-engine/datasets/catalog/NASA_NEX-GDDP) retrieved from Earth Engine, a given location, and two selected years to calculate the expected number of days that have a high temperature of 35 Celsius or greater for each year and the percentage change between years. Methods are further documented in the [Data Portal hazards repo](https://github.com/wri/cities-dataportal-hazards/wiki/1.-Data-methods). 

## GRE-1.2: Land surface temperature
### Definition
% built land with high (3C+ above built mean) land surface temperature during hot season
### Importance
### Methods

## GRE-1.3: Surface reflectivity 
### Definition
% built land with low (below 0.2 albedo) surface reflectivity 
### Importance
### Methods

## GRE-1.4: Tree cover
### Definition
% built land without tree cover
### Importance
### Methods

## GRE-2.1: Air pollutant emissions
### Definition
level and share of air pollutant emissions by pollutant and sector
### Importance
### Methods

## GRE-2.2: High pollution days
### Definition
# of days air pollutants are above WHO standards (NO2, SO2, CO, O3)
### Importance
### Methods

## GRE-2.3: PM2.5 exposure 
### Definition
% population exposed to annual average PM 2.5 concentrations above WHO standards
### Importance
### Methods

## GRE-3.1: Open space for public use
### Definition
% built-up area that is open space for public use
### Importance
### Methods

## GRE-3.2: Access to public open space
### Definition
% population with access to public open space within walking distance (400m)
### Importance
### Methods

## GRE-3.3: Access to tree cover 
### Definition
% population with threshold level (10%+) of tree cover within walking distance (400m)
### Importance
### Methods

## GRE-4.1: Flood exposure
### Definition
% built land cover exposed to coastal or riverine flooding and trend
### Importance
### Methods

## GRE-4.2: Extreme precipitation hazard
### Definition
Expected extreme precipitation event hazard (expected maximum mm precipitation in one day in 2050) and trend
### Importance
### Methods

## GRE-4.3: Land near flood plains
### Definition
% built land cover within less than (10m) height above nearest drainage
### Importance
### Methods

## GRE-4.4: Impervious surfaces
### Definition
% built land cover with impervious surfaces
### Importance
### Methods

## GRE-4.5: Vegetation cover 
### Definition
% built land cover with vegetation cover
Trends (significant loss or gain) of vegetation and water cover 
### Importance
### Methods

## GRE-4.6: Riparian vegetation
### Definition
% riparian zone with vegetation cover
### Importance
### Methods

## GRE-4.7: Vulnerable steep slopes
### Definition
% steep slopes without vegetation cover
### Importance
### Methods

## GRE-5.1: Greenhouse gas emissions
### Definition
Level and share of GHG emissions by pollutant and sector
### Importance
### Methods

## GRE-5.2: Climate change impact of trees
### Definition
Carbon flux from trees as percent of all emissions/sinks
### Importance
### Methods