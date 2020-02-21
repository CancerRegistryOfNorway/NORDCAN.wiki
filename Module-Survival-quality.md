# Survival quality module

The purpose of the survival quality module is to use the file from the Preprocess Enrichment-module to make aggregated data for predefined quality measurements for survival.

## End result
The end result of the survival quality module should look like this:

![](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_quality_survival.png)

## Key to understand end result
| **﻿Variable name**                         | **Description**                                                                                            | **How** |
|---------------------------------------|--------------------------------------------------------------------------------------------------------|-----|
| sex                                   | sex of patients                                                                                        |     |
| entity                                | [Entity](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Entities) for the cases                                                                                   |     |
| period                                | first year of 5-year period                                                                            |     |
| all cases                             | number of cases for that sex, entity and period                                                        |     |
| included cases                        | number of cases included in NORDCAN                                                                    |     |
| percentage included                   | percentage included cases                                                                              |     |
| percentage excl. due to age 90+       | percentage cases excluded because patient was older than 90 at time of diagnosis                       |     |
| percentage excl. due to DCO           | percentage cases excluded because they only have death certificate as basis of diagnosis               |     |
| percentage excl. due to autopsy       | percentage cases excluded because they only have an autopsy as basis of diagnosis                      |     |
| percentage excl. due to neg follow up | percentage cases excluded because date of diagnosis is after date of death/emigration/end of follow up |     |
| percentage excl. due to mult. cancer  | percentage cases excluded because of multiple primary cancers                                          |     |