# Call for data - Survival files

## 1. The survival call for data uses _the same cancer case file as incidence and prevalence_. 
## 2. Life table file to prepare in each country:

A national population life table containing the conditional probability of SURVIVING the next year for each combination of values of the demographic variables; age, year and sex.

This can be obtained, or calculated, using data from national official statistics for each country. Alternatively, downloaded from a general source like the Human Mortality Database https://www.mortality.org/

### Format of file
The format of the file should be semi-colon separated text file (.csv) using UTF-8 encoding.
Years to include: 1968–2018 (may include 2019/2020 if available)
Filename convention: aa_2018_lifetable_yyyy_mm_dd.CSV

aa: Two letter country code (ISO 3166-1 alpha-2 codes)
2018: “index year” / last year of NORDCAN incidence data
yyyy_mm_dd: file version numbering

Filename example: **no_2018_lifetable_2020_02_07.CSV**

**Variable naming:**        
| Variable name  | Variable label/explanation |
| ------------- | ------------- |
| _year | “calender year”  |
| sex  | “1-males or 2-females” |
| _age | "age (years)" |
| prob | “conditional probability for surviving one year” |

Data Sorted by: _year  sex  _age

Observations uniquely identified by combinations of variables: _year sex  _age

Example records for Norway:  
2018;2;0;.997833  
2018;2;1;.999895  
2018;2;2;.999966
