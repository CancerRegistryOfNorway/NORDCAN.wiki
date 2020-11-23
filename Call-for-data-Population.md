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

Projections should have the same data format as the population file, but have 1-year age groups for each year and sex instead of 5-year age groups. 
NORDPRED uses 5 x 5-year periods for predictions, so 25 years of population predictions is ideal. It might be - if it is not possible to deliver 25 years - that the program can run on 20 years, just filling out '0' in the last period. Midyear population is the most important for the population projections. 

The agegroup column should start from 1 and have at least age groups 1-101, where age group 101 is for ages 100+.

The first year in this table should be the one after the last year in the population size table.

This table does not need to be stratified by region.

Here's what this table should look like:

| sex| year| agegroup| pop_midyear| pop_endofyear|
|---:|----:|--------:|-----------:|-------------:|
|   1| 2019|        1|     24024.0|         23385|
|   1| 2019|        2|     25422.0|         24848|
|   1| 2019|        3|     26754.5|         26180|
|   1| 2019|        4|     28222.5|         27458|
|   1| 2019|        5|     29602.0|         29122|
|   1| 2019|        6|     30481.5|         30194|
|   1| 2019|        7|     31103.0|         30895|
|   1| 2019|        8|     31483.5|         31421|
|   1| 2019|        9|     32012.0|         31661|
|   1| 2019|       10|     32236.5|         32457|