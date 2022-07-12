# Quality tables
The aim of the quality tables is to give information on number of included/excluded cases in NORDCAN, and the reasons for exclusion. 

## Quality tables for incidence, prevalence and mortality
### General quality table
Filename: nordcan_statistics_incidence_quality_general_for_[country]_by_sex_entity_period_5_region

| column heading | description | calculation |
| ----|----|----|
| **sex**|Sex|Use variable sex|
| **period_5**|5-year diagnostic period|Use variable period|
| **entity**|Cancer site/entity|Use variables entity_level_30, entity_level_20, entity_level_13, entity_level_12, entity_level_11, entity_level_10|
| **region**|Regional place of residence|Use variable region|
| **no_inc_cases**|Number of included cancer cases|Count number of cases with value '0' in "excl_imp_total" in the cancer_record_count_dataset|
| **no_deaths**|Number of included cancer deaths|Count number of deaths in the cancer_death_count_dataset|
| **mv**|Percentage cancer cases morphologically verified|Percentage of included cases (excl_imp_total = 0) with bod = 4, 5, 6 or 7 in the cancer_record_count_dataset|
| **dco**|Percentage cancer cases based on death certificate only|Percentage of included cases (excl_imp_total = 0) with bod = 0 in the cancer_record_count_dataset|
| **mi**|Mortality to incidence ratio|Calculate the ratio between number of cancer deaths and number of cancer cases (divide mortality with incidence)|

### Exclusion table
Filename: nordcan_statistics_incidence_quality_exclusion_for_[country]_by_sex_entity_period_5_region

| column heading | description | calculation |
| ----|----|----|
| **sex**|Sex|Use variable sex|
| **period_5**|5-year diagnostic period|Use variable period|
| **entity**|Cancer site/entity|Use variables entity_level_30, entity_level_20, entity_level_13, entity_level_12, entity_level_11, entity_level_10|
| **region**|Regional place of residence|Use variable region|
|**no_cases_original**|Original number of cases in raw data set|Count all cases in cancer_record_count_dataset|
|**no_cases_included**|Included number of cases|Count number of cases with value '0' in "excl_imp_total" in the cancer_record_count_dataset|
|**missing_icd10**|Percentage cases excluded due to missing ICD-10-code|Number of cases in cancer_record_count_dataset with excl_imp_icd10conversion = 1 divided by no_cases_original (total number of cases)|
|**benign_insitu**|Percentage cases excluded due to being regarded as benign or in situ|Number of cases in cancer_record_count_dataset with excl_imp_benign = 1 divided by no_cases_original (total number of cases)|
|**entity_missing**|Percentage cases excluded due to entity missing. Can be due to erronous ICD10-code or an ICD-10-code not included in any entities|Number of cases in cancer_record_count_dataset with excl_imp_entitymissing = 1 divided by no_cases_original (total number of cases)|
|**multiple_primary**|Percentage cases excluded due to being regarded as a multiple primary case in the IARCcrgTool|Number of cases in cancer_record_count_dataset with excl_imp_duplicate = 1 divided by no_cases_original (total number of cases)|


## Quality table for survival
Filename: nordcan_statistics_survival_quality_for_[country]_by_sex_entity_period_5