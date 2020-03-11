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

## CoD-versions 
|             | ICD-6     | ICD-7     | ICD-8     | ICD-9     | ICD-10   | ICD-O-3        |
|-------------|-----------|-----------|-----------|-----------|----------|----------------|
|Denmark      |           |           |           |           |          |                |
|Faroe Islands|           |           |           |           |          |                |
|Finland      |           |           | 1969-1988 | 1987-1995 | 1996 --> | 1953 --> (FCR) |
|Greenland    |           |           |           |           |          |                |
|Iceland      |           | 1951-1970 | 1971-1980 | 1981-1995 | 1996 --> |                |
|Norway       | 1951-1957 | 1958-1968 | 1969-1985 | 1986-1995 | 1996 --> |                |
|Sweden       | 1952-1957 | 1958-1968 | 1969-1986 | 1987-1996 | 1997 --> |                |