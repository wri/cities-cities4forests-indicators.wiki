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
| [GRE-1.1](#gre-11-expected-extreme-heat-event-hazard) | Expected extreme heat event hazard (expected days above 35C in 2050) and trend |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-heat_hazard.ipynb)|
| [GRE-1.2](#gre-12-land-surface-temperature) | % built land with high (3C+ above built mean) land surface temperature during hot season |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-LSTbyLULC.ipynb)|
| [GRE-1.3](#gre-13-surface-reflectivity) | % built land with low (below 0.2 albedo) surface reflectivity |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-AlbedobyLULC.ipynb)|
| [GRE-1.4](#gre-14-tree-cover) | % built land without tree cover | SDG 15.1.1, SICB-11 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-TreeCoverbyLULC.ipynb)|
| [GRE-3.1](#gre-31-open-space-for-public-use) | % built-up area that is open space for public use | SDG 11.7.1 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-BuiltupOpenSpace.ipynb)|
| [GRE-3.2](#gre-32-access-to-public-open-space) | % population with access to public open space within walking distance (400m) |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-PopwOpenSpace%2BTreeCover.ipynb)|
| [GRE-3.3](#gre-33-access-to-tree-cover) | % population with threshold level (10%+) of tree cover within walking distance (400m) |  | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-PopwOpenSpace%2BTreeCover.ipynb)|
| [GRE-4.5](#gre-45-vegetation-and-water-cover) | Trends (significant loss or gain) of vegetation and water cover | SDG 6.6.1 | Draft | [link to notebook](https://github.com/wri/cities-urbanshift/blob/emackres-patch-1/baseline-indicators/greenspace/scripts/Greenspace-NDVI-NDWI_trends.ipynb)|


# Indicator relevance and methods 

## GRE-1.1: Expected extreme heat event hazard 
### Definition 
Expected extreme heat event hazard (expected days above 35C in 2050) and trend (% change in number of days meeting 35C threshold between 2020 and 2050)

### Relevance
Understanding the hazard presented by extreme heat and the likely future change of that hazard can inform the importance of planning for an extreme heat event and investing in infrastructure--like trees--that can help mitigate its impacts. 

### Methods
This indicator uses data from the [NEX-GDDP climate projections](https://developers.google.com/earth-engine/datasets/catalog/NASA_NEX-GDDP) retrieved from Earth Engine, a given location, and two selected years to calculate the expected number of days that have a high temperature of 35 Celsius or greater for each year and the percentage change between years. Methods are further documented in the [Data Portal hazards repo](https://github.com/wri/cities-dataportal-hazards/wiki/1.-Data-methods). 

## GRE-1.2: Land surface temperature
### Definition
% built land with high (3C+ above built mean) land surface temperature during hot season
### Relevance
### Methods

## GRE-1.3: Surface reflectivity 
### Definition
% built land with low (below 0.2 albedo) surface reflectivity 
### Relevance
### Methods

## GRE-1.4: Tree cover
### Definition
% built land without tree cover
### Relevance
### Methods

## GRE-3.1: Open space for public use
### Definition
% built-up area that is open space for public use
### Relevance
### Methods

## GRE-3.2: Access to public open space
### Definition
% population with access to public open space within walking distance (400m)
### Relevance
### Methods

## GRE-3.3: Access to tree cover 
### Definition
% population with threshold level (10%+) of tree cover within walking distance (400m)
### Relevance
### Methods

## GRE-4.5: Vegetation and water cover 
### Definition
Trends (significant loss or gain) of vegetation and water cover 
### Relevance
### Methods

