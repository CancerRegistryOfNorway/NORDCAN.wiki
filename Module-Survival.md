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

## End result
The end result of the survival module should look like this: 

![](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_quality_survival.png)

## Key to understand end result
| **Variable name** | **Description**                                                                                                                                                  | **How**                                                        |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------|
| sex           | sex of patients                                                                                                                                              |                                                            |
| entity        | [Entity](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Entities) for the cases                                                                                                                                       |                                                            |
| period        | first year of 5-year period                                                                                                                                  |                                                            |
| age-group     | [Age group](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) for the cases                                                                                                                                     | See specific age-groups for survival. Dependant on entity. |
| c1yr          | number of cases for that sex, entity, period and age group included in 1-year survival                                                                       |                                                            |
| rs1yr         | relative 1-year survival for that sex, entity, period and age group                                                                                          |                                                            |
| LL_rs1yr      | 95% confidence interval (lower limit) for 1-year relative survival                                                                                           |                                                            |
| UL_rs1yr      | 95% confidence interval (upper limit) for 1-year relative survival                                                                                           |                                                            |
| i_1yr         | indicates that two or more age groups pr periods have been combined to get sufficient number of patients to calculate survival for 1-year relative survival  |                                                            |
| c5yr          | number of cases for that sex, entity, period and age group included in 5-year survival                                                                       |                                                            |
| rs5yr         | relative 5-year survival for that sex, entity, period and age group                                                                                          |                                                            |
| LL_rs5yr      | 95% confidence interval (lower limit) for 5-year relative survival                                                                                           |                                                            |
| UL_rs5yr      | 95% confidence interval (upper limit) for 5-year relative survival                                                                                           |                                                            |
| i_5yr         | indicates that two or more age groups pr periods have been combined to get sufficient number of patients to calculate survival for 5-year relative survival  |                                                            |
| c10yr         | number of cases for that sex, entity, period and age group included in 10-year survival                                                                      | Only for breast and prostate cancer.                       |
| rs10yr        | relative 10-year survival for that sex, entity, period and age group                                                                                         | Only for breast and prostate cancer.                       |
| LL_rs10yr     | 95% confidence interval (lower limit) for 10-year relative survival                                                                                          | Only for breast and prostate cancer.                       |
| UL_rs10yr     | 95% confidence interval (upper limit) for 5-year relative survival                                                                                           | Only for breast and prostate cancer.                       |
| i_10yr        | indicates that two or more age groups pr periods have been combined to get sufficient number of patients to calculate survival for 10-year relative survival |                                                            |