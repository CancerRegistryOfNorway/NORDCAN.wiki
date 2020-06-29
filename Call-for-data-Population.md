# Call for data - Population files

## Format of raw data file
The format of the raw data file should be semi-colon separated text file (.csv) using UTF-8 encoding. Filename convention: aa_2018_population_yyyy_mm_dd_hh_mm.CSV

aa: Two letter country code (ISO 3166-1 alpha-2 codes) 2018: “index year” / last year of NORDCAN population data yyyy_mm_dd_hh_mm: file version numbering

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
For predictions in NORDCAN, population projections are needed. They can be obtained from the national statistics bureaus. All projections contains a high growth projection, a main projection and a low growth projection. We use the main (medium) projection in NORDCAN. 

Projections should have the same data format as the population file, but have 1-year age groups for each year and sex instead of 5-year age groups. 
NORDPRED uses 5 x 5-year periods for predictions, so 25 years of population predictions is ideal. It might be - if it is not possible to deliver 25 years - that the program can run on 20 years, just filling out '0' in the last period. 

Filename example: NO_2018_PROJECTION_2020_02_23_13_10.CSV