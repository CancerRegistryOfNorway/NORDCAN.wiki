# Functionality of the incidence module

The purpose of the incidence module is to use the file from the Preprocess Enrichment-module to make aggregated data about number of cases per year for each combination of region/country, sex, entity and 5-year age group. 

## End result
The end result of the incidence module should look like this:  

![country_incidence_cases](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_incidence_cases.png)

## Key to understand end result
| ﻿Variable name | Description | How |
|-------------------|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| per | first year of 5-year period |  |
| sex | sex of patients |  |
| entity | See Entities (link will come soon) |  |
| geo | See [Regions](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Regions) |  |
| cases | number of cases for that sex, entity, period and country/region |  |
| MV_percent_round | percentage of cases morphologically verified |  |
| DCO_percent_round | percentage of cases with DCO as basis |  |
| mi_percent_round | mortality-to-incidence ratio |  |
