# Quality of incidence, mortality and prevalence module

The purpose of the IMP quality module is to use the file from the Preprocess Enrichment-module to make aggregated data for predefined quality measurements for incidence, mortality and prevalence.   

This file should only be made for the whole country. Not for the different regions. 

## End result
The end result of the IMP quality module should look like this: 

![](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_quality_incidence_mortality.png)

## Key to understand end result
| ﻿**Variable name**     | **Description**                                                     | **How** |
|-------------------|-----------------------------------------------------------------|-----|
| per               | first year of 5-year time period                                |     |
| sex               | sex of patients                                                 |     |
| entity            | [Entity](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Entities) for the cases                                          |     |
| geo               | [Region](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) for the cases                                            |     |
| cases             | number of cases for that sex, entity, period and country/region |     |
| MV_percent_round  | percentage of cases morphologically verified                    |     |
| DCO_percent_round | percentage of cases with DCO as basis                           |     |
| mi_percent_round  | mortality-to-incidence ratio                                    |     |