# Preprocess Enrichment module

The main purpose of the preprocess Enrich module is to enrich the quality assured raw data file with information necessary for further steps in the data flow. 

The enrich module partly depends on conversions and checks done in the [IARCcrgCheckTool](iacr.com.fr/index.php?option=com_content&view=article&id=72:iarccrgtools&catid=68&Itemid=445). 

## End result
The end result of the preprocess Enrich module is an enriched version of the raw data file extracted from each registry (see [Call for data - Incidence](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Call-for-data---Incidence) and [Preprocess QA module](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Module-PreprocessQA)). 

### Format of file
The format of the file should be semi-colon separated text file (.csv) using UTF-8 encoding. Filename convention: aa_2018_incidence_yyyy_mm_dd_hh_mm.CSV

aa: Two letter country code (ISO 3166-1 alpha-2 codes) 2018: “index year” / last year of NORDCAN incidence data yyyy_mm_dd_hh_mm: file version numbering

Filename example: no_2018_incidence_2020_02_23_13:10.CSV

## Enrichment done in the module
| ﻿Variable name 	| Variable label/description 	| Format/Length 	| Mandatory Nordcan/JRC	| Coding 	| Origin 	|
|--------------------	|----------------------------------------------------------------------	|---------------	|-----------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| mob 	| Month of birth 	| F2 	| JRC 	| 1 to 12<br>Unknown = '7' 	| Created by R-program from date_of_birth 	|
| yob 	| Year of birth 	| F4 	| Nordcan / JRC 	| > 1842 and < current year 	| Created by R-program from date_of_birth 	|
| moi 	| Month of incidence 	| F2 	| JRC 	| 1 to 12<br>Unknown = '7' 	| Created by R-program from date_of_incidence 	|
| yoi 	| Year of incidence 	| F4 	| Nordcan / JRC 	| > 1941 and < current year 	| Created by R-program from date_of_incidence 	|
| mof 	| Month of last known vital status 	| F4 	| JRC 	| 1 to 12<br>Unknown = '7' 	| Created by R-program from end_of_followup 	|
| yof 	| Year of last known vital status 	| F4 	| Nordcan / JRC 	| > 1941 and < current year 	| Created by R-program from end_of_followup 	|
| surv_time 	| Duration of survival in days 	| F4 	| Nordcan / JRC 	| > 0 	| Created by R-program from date_of_incidence and end_of_followup<br>If Autopsy = 1 then Surv_time = 0 	|
| icd10 	| ICD10-code for each case 	| F4 	| Nordcan 	|  	| Created by IARCcrgCheckTool 	|
| entity_level1 	| Cancer site/grouping of cancer sites according to NORDCAN-definition 	| F3 	| Nordcan 	|  	| Created by R-program from ICD10 and Morpho (lymphomas and leukaemias)<br>Only lowest level entities are set here. Grouping of entities are done when aggregating data. 	|
| entity_level2 	| Cancer site/grouping of cancer sites according to NORDCAN-definition 	| F3 	| Nordcan	|  	| Created by R-program from ICD10 and Morpho (lymphomas and leukaemias)<br>Only lowest level entities are set here. Grouping of entities are done when aggregating data. 	|
| entity_level3 	| Cancer site/grouping of cancer sites according to NORDCAN-definition 	| F3 	| Nordcan 	|  	| Created by R-program from ICD10 and Morpho (lymphomas and leukaemias)<br>Only lowest level entities are set here. Grouping of entities are done when aggregating data. 	|
| entity_level4 	| Cancer site/grouping of cancer sites according to NORDCAN-definition 	| F3 	| Nordcan 	|  	| Created by R-program from ICD10 and Morpho (lymphomas and leukaemias)<br>Only lowest level entities are set here. Grouping of entities are done when aggregating data. 	|
| entity_level5 	| Cancer site/grouping of cancer sites according to NORDCAN-definition 	| F3 	| Nordcan 	|  	| Created by R-program from ICD10 and Morpho (lymphomas and leukaemias)<br>Only lowest level entities are set here. Grouping of entities are done when aggregating data. 	|
| agegroup 	| 5-year age groups for age at diagnosis 	| F2 	| Nordcan 	|  	| Created by R-program from Age 	|
| agr_all_ages 	| Agegroup for survival all ages together 	| F2 	| Nordcan 	|  	| Created by R-program from Age 	|
| agr_bone 	| Agegroups to be used for survival analysis of bone, Hodgkin and testis 	| F2 	| Nordcan 	|  	| Created by R-program from Age 	|
| agr_all_sites 	| Agegroups to be used for other survival analysis 	| F2 	| Nordcan 	|  	| Created by R-program from Age 	|
| period 	| First year of each 5-year period for date of incidence 	| A4 	| Nordcan 	| Last year of the last 5-year period = Last year of incidence 	| Created by R-program from YoI (or alternatively from Date_of_Incidence) 	|
| excluded_ipm 	| Excluded from the incidence, prevalence or mortality-files 	| F2 	| Nordcan 	| 1 = No conversion from ICD-O-2 to ICD-O-3<br>2 = Error during check<br>3 = No conversion from ICD-O-3 to ICD-10<br>4 = Benign tumor in multiple check<br>5 = Duplicate in multiple check<br>9 = Could not be converted to NORDCAN entity 	| Created by R-program from results from IARCcrgCheckTools and from Entities 	|
| excluded_s 	| Excluded from the survival-file 	| F2 	| Nordcan 	| 1 = Age 90+<br>2 = DCO3 = Autopsy<br>4 = Negative follow up 	| Created by R-program from Age, BoD, Autopsy and Surv_time. 	|
| clinical_stage 	| Calculation of stage using cTNM 	| A4 	| No 	|  	| Created by R-program from ct, cn, cm 	|
| pathological_stage 	| Calculation of stage using pTNM 	| A4 	| No 	|  	| Created by R-program from pt, pn, pm<br>See comment above 	|
| tnm_group 	| Grouping of ICD-10-codes fr solid tumors in TNM-manuals 	| F2 	| No 	|  	|  	|