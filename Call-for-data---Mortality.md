# Call for data - Mortality file

## Format of raw data file
The format of the raw data file should be semi-colon separated text file (.csv) using UTF-8 encoding. Filename convention: aa_2018_mortality_yyyy_mm_dd_hh_mm.CSV

aa: Two letter country code (ISO 3166-1 alpha-2 codes) 2018: “index year” / last year of NORDCAN mortality data yyyy_mm_dd_hh_mm: file version numbering

Filename example: no_2018_mortality_2020_02_23_13_10.CSV

# Data to be extracted:
| ﻿Variable name | Variable description | Format/Size | Coding |
|------------------|--------------------------------------------------------------------------------------|-------------|---------------------------------------|
| year | Year of death | A4 | >1941<current year <br> 9999 = Unknown |
| sex | Sex of population | F1 | 1 = Male <br> 2 = Female <br>3 = Other & unknown |
| region | Country/region | F2 | See [Regions](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) |
| agegroup | 5-year age group | F2 | See [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) |
| icd_code | Cause of Death | A5 | Valid code in ICD <br> 99999 |
| icd_version | ICD-version used in that record | F2 | 7 = ICD7 <br> 8 = ICD8 <br> 9 = ICD9 <br> 10 = ICD10 |
| death_count | Number of deaths for the combination of year of death, sex, region, agegroup and CoD | F4 |  |

## CoD-versions 
|             | ICD-6     | ICD-7     | ICD-8     | ICD-9     | ICD-10   | ICD-O-3        |
|-------------|-----------|-----------|-----------|-----------|----------|----------------|
|Denmark      | 1951-1957 | 1958-1968 | 1969-1993 |           | 1994 --> |                |
|Faroe Islands|           |           |           |           |          |                |
|Finland      |           |           | 1969-1988 | 1987-1995 | 1996 --> | 1953 --> (*)   |
|Greenland    |           |           |           |           |          |                |
|Iceland      |           | 1951-1970 | 1971-1980 | 1981-1995 | 1996 --> |                |
|Norway       | 1951-1957 | 1958-1968 | 1969-1985 | 1986-1995 | 1996 --> |                |
|Sweden       | 1952-1957 | 1958-1968 | 1969-1986 | 1987-1996 | 1997 --> |                |

(*) Finland computes death counts by cancer site in-house using cancer records which are coded in ICD-O-3;
  Statistics Finland offers similar data under varying coding schemas and their data starts substantially
  later