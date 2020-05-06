# Functionality of the incidence module

The purpose of the incidence module is to use the file from the Preprocess Enrichment-module to make aggregated data about number of cases per year for each combination of region/country, sex, entity and 5-year age group. 

## End result
The end result of the incidence module should look like this:  

![country_incidence_cases](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_incidence_cases.png)

## Key to understand end result
| ﻿"Variable name" 	| Description                                               	| How                                                                                                                              	|
|-----------------	|-----------------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------	|
| entity          	| Entities code the case(s) belong to                       	|                                                                               	|
| age             	| 5-year Age groups the case(s) belong to                   	| 	|
| year            	| year of diagnosis for the case(s)                         	| |
| cm              	| number of cases per entity, agegroup and year for males   	| |
| ck              	| number of cases per entity, agegroup and year for females 	| |
| region          	| Region the case(s) belong to                              	| |