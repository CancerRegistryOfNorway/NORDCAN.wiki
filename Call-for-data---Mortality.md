# Call for data - Mortality file

| ﻿Variable name | Variable description | Format/Size | Coding |
|------------------|--------------------------------------------------------------------------------------|-------------|---------------------------------------|
| Year_Death | Year of death | A4 | >1941<current year <br> 9999 = Unknown |
| Sex | Sex of population | F1 | 1 = Male <br> 2 = Female <br>3 = Other & unknown |
| Region | Country/region | F2 | See [Regions](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) |
| Agegroup | 5-year age group | F2 | See [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) |
| CoD | Cause of Death | A5 | Valid code in ICD <br> 99999 |
| ICDVersion | ICD-version used in that record | F2 | 7 = ICD7 <br> 8 = ICD8 <br> 9 = ICD9 <br> 10 = ICD10 |
| Number_of_Deaths | Number of deaths for the combination of year of death, sex, region, agegroup and CoD | F4 |  |