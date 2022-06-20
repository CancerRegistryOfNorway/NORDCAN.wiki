# Call for data - Population

### File - type and name
The prepared file needs to be in a format that can be read into R.  
There are no rules for filename. Examples in instructions use the name **general_population_size_dataset**.  

### Data types
A = String/char format  
F = Number/integer format  
Size = maximum allowed size for the variable  
Example: A50 = String variable, allowing maximum 50 characters/numbers.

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

* Projections have almost the same data format as the population file, but have 1-year age groups for each year and sex instead of 5-year age groups. 
* NORDPRED uses 5 x 5-year periods for predictions, so 25 years of population predictions is ideal. Minimum prediction year should be last year predicted + 6 years, so if predicting until 2040, it should be population projection until 2046. 
* Midyear population is the most important for the population projections, so this is what we ask you to deliver in this file. 
* The first year in this table should be the one after the last year in the population size table.  
* Population for all ages should be included.   
* Population for the whole country and for each region must be included.   

This table must look like like this:

| year| sex| age| region| pop_midyear|
|----:|---:|---:|------:|-----------:|
| 2030|   1|  10|     50|      2917.5|
| 2030|   1|  10|     51|      2918.5|
| 2030|   1|  10|     52|      2916.0|
| 2030|   1|  10|     53|      2920.5|
| 2030|   1|  10|     54|      2911.5|
| 2030|   2|  10|     50|      2966.0|
| 2030|   2|  10|     51|      2945.5|
| 2030|   2|  10|     52|      2916.5|
| 2030|   2|  10|     53|      2999.0|
| 2030|   2|  10|     54|      2900.5|
