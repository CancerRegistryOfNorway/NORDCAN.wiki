# Functionality of the mortality module

The purpose of the mortality module is to use the file from the mortality module to make aggregated data about number of deaths per year for each combination of region/country, sex, entity and 5-year age group. 

## End result
The end result of the mortality module should look like this: 
 
![](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_mortality_cases.png)

## Key to understand end result
| ﻿**Variable name** | **Description**                                                                                                       | How |
|-----------------|----------------------------------------------------------------------------------------------------------------------|-----|
| entity          | [Entity](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Entities)      |  |
| age             | [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) |     |
| year            | year of death for the patient(s)                                                                                     |     |
| cm              | number of deaths for males                                                                                           |     |
| ck              | number of deaths for females                                                                                         |     |
| region          | [Regions](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions)                |     |
