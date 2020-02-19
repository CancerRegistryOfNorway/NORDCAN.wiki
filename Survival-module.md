# Survival module

## Method
28 January Plan A:  Age-standardised Ederer II (E2std), using Stata strs  
28 January Plan B:  Pohar-Perme with Brenner individual weights (PP_iw), using Stata stnet

Following the Oslo meeting, Bjarte Aagnes have consulted with Paul Lambert, Therese Andersson and Mark Rutherford  from the SURVMARK group about choice of methods.

The NORDCAN secretariat prefers to use PP_iw for the beta-version of the NORDCAN survival. The PP_iw, using Brenner individual weighting, ensures faster delivery as it does not require aggregation over calendar time and age groups, which E2std does if any age group used for weighting does not have observations. 
  
**07 February Plan A:  Pohar-Perme with Brenner individual weights (PP_iw), using Stata stnet**

**References:**

http://pauldickman.com/software/stnet/stnet/
Coviello, E., Seppä, K., Dickman, P. W., & Pokhrel, A. (2015). Estimating Net Survival using a Life-Table Approach. The Stata Journal, 15(1), 173–185. https://doi.org/10.1177/1536867X1501500111

Pohar Perme M, Esteve J, Rachet B. Analysing population-based cancer survival - settling the controversies. BMC Cancer. 2016;16(1):933. doi: 10.1186/s12885-016-2967-9

Progress in cancer survival, mortality, and incidence in seven high-income countries 1995–2014 (ICBP SURVMARK-2): a population-based study. Lancet Oncol 2019; 20: 1493–505 
https://www.thelancet.com/action/showPdf?pii=S1470-2045%2819%2930456-5 

## To prepare in each country

A national population life table containing the conditional probability of SURVIVING the next year for each combination of values of the demographic variables; age, year and sex.

This can be obtained, or calculated, using data from national official statistics for each country. Alternatively, downloaded from a general source like the Human Mortality Database https://www.mortality.org/

### Format of file
The format of the file should be semi-colon separated text file (.csv) using UTF-8 encoding.
Years to include: 1968–2018 (may include 2019/2020 if available)
Filename convention: AA_2018_LIFETABLE_YYYY_MM_DD.CSV

AA: Two letter country code (ISO 3166-1 alpha-2 codes)
2018: “index year” / last year of NORDCAN incidence data
YYYY_MM_DD: file version numbering

Filename example: **NO_2018_LIFETABLE_2020_02_07.CSV**

**Variable naming: **        
| Variable name  | Variable label/explanation |
| ------------- | ------------- |
| _year | “calender year”  |
| sex  | “1-males or 0-females” |
| _age | "age (years)" |
| prob | “conditional probability for surviving one year” |

Data Sorted by: _year  sex  _age

Observations uniquely identified by combinations of variables: _year sex  _age

Example records for Norway:  
2018;0;0;.997833  
2018;0;1;.999895  
2018;0;2;.999966
