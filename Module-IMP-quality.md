# Quality of incidence, mortality and prevalence module

The purpose of the IMP quality module is to use the file from the Preprocess Enrichment-module to make aggregated data for predefined quality measurements for incidence, mortality and prevalence.   

This file should only be made for the whole country. Not for the different regions. 

## End result
The end result of the IMP quality module should look like this: 

![](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_quality_incidence_mortality.png)

## Key to understand end result
| ﻿**Variable name**     | **Description**                                                     | **How** |
|-------------------|-----------------------------------------------------------------|-----|
| period               | first year of 5-year time period                                |     |
| sex               | sex of patients                                                 |     |
| entity            | [Entity](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Entities) for the cases                                          |     |
| region               | [Region](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) for the cases                                            |     |
| cancer_record_count             | total number of cases |     |
| cancer_record_count_included             | number of cases where excl_imp_total == 0|     |
| percentage_included             | percentage of cases where excl_imp_total == 0|     |
| percentage_mv  | percentage of cases morphologically verified                    |     |
| percentage_dco | percentage of cases with DCO as basis                           |     |
| mi_ratio  | mortality-to-incidence ratio                                    |     |