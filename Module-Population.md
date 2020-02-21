# Functionality of the population module

The purpose of the population module is to use the file from the Population module to prepare the population files necessary to calculate rates for incidence, prevalence and mortality. 

## End result
The end result of the population module should look like this:

![](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_pop_cases.png)

## Key to understand end result
| **Variable name** | **Description**                          | **How** |
|---------------|--------------------------------------|-----|
| age           | 5-year [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) for the population |     |
| year          | year for the population group        |     |
| region        | [Region](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) for the population            |     |
| cmm           | population men midyear               |     |
| cme           | population men end of year           |     |
| ckm           | population women midyear             |     |
| cke           | population women end of year         |     |