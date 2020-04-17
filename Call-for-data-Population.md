# Call for data - Population files

## Format of raw data file
The format of the raw data file should be semi-colon separated text file (.csv) using UTF-8 encoding. Filename convention: AA_2018_POPULATION_YYYY_MM_DD_HH_MM.CSV

AA: Two letter country code (ISO 3166-1 alpha-2 codes) 2018: “index year” / last year of NORDCAN population data YYYY_MM_DD_HH_MM: file version numbering

Filename example: NO_2018_POPULATION_2020_02_23_13_10.CSV

## Population file
| Variable name | Variable description | Format/Size | Coding |  
|---------------|-------------------------------------------------------------------------------------|-------------|---------------------------------------------------------------------------------------------|
| year | Year of population count | A4 | >1941<current year <br> 9999 | 
| sex | Sex of population | F1 | 1 = Male <br> 2 = Female <br> 3 = Other & unknown | 
| region | Country/region | F2 | See [Regions](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) | 
| agegroup | 5-year age group for the population | F2 | See [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) | 
| pop_endofyear | Population at the end of each year for the combination of sex, region and age-group | F7 |  |  
| pop_midyear | Population at mid-year for the combination of sex, region and age-group | F7 |  |  

## Population projections
For predictions in NORDCAN, population projections are needed. They can be obtained from the national statistics bureaus. All projections contains a high growth projection, a main projection and a low growth projection. We use the main projection in NORDCAN. 