# Output

The NORDCAN R/Stata creates the following output files: 

## Incidence

| ﻿Variable name 	| Description                                               	| How                                                                                                                              	|
|-----------------	|-----------------------------------------------------------	|----------------------------------------------------------------------------------------------------------------------------------	|
| entity          	| Entities code the case(s) belong to                       	|                                                                               	|
| agegroup             	| 5-year Age groups the case(s) belong to                   	| 	|
| year            	| year of diagnosis for the case(s)                         	| |
| sex            	| sex                         	| |
| region          	| Region the case(s) belong to                              	| |
| cancer_record_count   | Number of cancer records in stratum                               	| |

## Prevalence

| ﻿**Variable name** | **Description**                      |**How**|
|---------------|----------------------------------|-------|
| region        | [Region](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Regions) for the prevalent cases   |       |
| year_of_observation          | the end of each year given here is the point of observation          |       |
| entity        | [Entity](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Entities) for the prevalent cases |       |
| agegroup           | 5-year [Age groups](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Specification-Age-groups) for the cases  |       |
| sex         | sex     |       |
| full_years_since_entry      | full years between the point of observation and time of entry         |       |
| prevalent_patient_count      | number of prevalent cancer patients in stratum         |       |