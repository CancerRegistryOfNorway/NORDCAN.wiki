# Call for data - Population file

| Variable name | Variable description | Format/Size | Coding |  |  |
|---------------|-------------------------------------------------------------------------------------|-------------|---------------------------------------------------------------------------------------------|---|---|
| Year | Year of population count | A4 | >1941 < current year9999 |  |  |
| Sex | Sex of population | F1 | 1 = Male2 = Female3 = Other & unknown |  |  |
| Region | Country/region | F2 | See [Regions](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Regions) |  |  |
| Agegroup | 5-year age group for the population | F2 | See [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Age-groups) |  |  |
| Pop_EndOfYear | Population at the end of each year for the combination of sex, region and age-group | F7 |  |  |  |
| Pop_MidYear | Population at mid-year for the combination of sex, region and age-group | F7 |  |  |  |