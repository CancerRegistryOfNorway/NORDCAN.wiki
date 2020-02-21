# Functionality of the prevalence module

The purpose of the prevalence module is to use the file from the Preprocess Enrichment-module to make aggregated data about number of persons still alive 1 year, 3 years, 5 years, 10 years after their diagnosis and total number of persons still alive, regardless of time of diagnosis for each combination of region/country, sex, entity and 5-year age group. 

## End result
The end result of the prevalence module should look like this:

![](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_preva_region.png)

## Key to understand end result
| ﻿**Variable name** | **Description**                      |**How**|
|---------------|----------------------------------|-------|
| region        | [Region](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) for the prevalent cases   |       |
| year          | Year of prevalent cases          |       |
| entity        | [Entity](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Entities) for the prevalent cases |       |
| age           | 5-year [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) for the cases  |       |
| prevm         | prevalent cases among men        |       |
| prevk         | prevalent cases among women      |       |
| survival      | prevalence time in years         |       |