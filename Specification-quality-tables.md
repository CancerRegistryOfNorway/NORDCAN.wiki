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
| **no_cases_included**|Number of included cancer cases|Count number of cases with value '0' in "excl_imp_total" in the cancer_record_count_dataset|
| **no_cases_death**|Number of included cancer deaths|Count number of deaths in the cancer_death_count_dataset|
| **pct_mv**|Percentage cancer cases morphologically verified|Percentage of included cases (excl_imp_total = 0) with bod = 5, 6 or 7 in the cancer_record_count_dataset|
| **pct_dco**|Percentage cancer cases based on death certificate only|Percentage of included cases (excl_imp_total = 0) with bod = 0 in the cancer_record_count_dataset|
| **ratio_mi**|Mortality to incidence ratio|Calculate the ratio between number of cancer deaths and number of cancer cases (divide mortality with incidence)|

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
|**pct_cases_included**|Percentage cases included|no_cases_included divided by no_cases_original|
|**pct_missing_icd10**|Percentage cases excluded due to missing ICD-10-code|Number of cases in cancer_record_count_dataset with excl_imp_icd10conversion = 1 divided by no_cases_original (total number of cases)|
|**pct_benign_insitu**|Percentage cases excluded due to being regarded as benign or in situ|Number of cases in cancer_record_count_dataset with excl_imp_benign = 1 divided by no_cases_original (total number of cases)|
|**pct_missing_entity**|Percentage cases excluded due to entity missing. Can be due to erronous ICD10-code or an ICD-10-code not included in any entities|Number of cases in cancer_record_count_dataset with excl_imp_entitymissing = 1 divided by no_cases_original (total number of cases)|
|**pct_multiple_primary**|Percentage cases excluded due to being regarded as a multiple primary case in the IARCcrgTool|Number of cases in cancer_record_count_dataset with excl_imp_duplicate = 1 divided by no_cases_original (total number of cases)|


## Quality table for survival
Filename: nordcan_statistics_survival_quality_for_[country]_by_sex_entity_period_5

| column heading | description | calculation |
| ----|----|----|
| **sex**|Sex|Use variable sex|
| **period_5**|5-year diagnostic period|Use variable period|
| **entity**|Cancer site/entity|Use variables entity_level_30, entity_level_20, entity_level_13, entity_level_12, entity_level_11, entity_level_10|
|**no_inc_cases**|Total number of included cases in incidence|Count number of cases with value '0' in "excl_imp_total" in the cancer_record_count_dataset|
|**no_surv_cases**|Total number of cases included in survival calculations|Must be taken from the survival file in Stata|
|**percentage_included_survial**|Percentage cases included in survival|no_surv_cases divided by no_inc_cases|
|**age90**|Percentage excluded from survival due to being 90 years or older at time of diagnosis|Count cases with excl_surv_age = 1 in cancer_record_count_dataset|
|**dco**|Percentage excluded from survival due to being a death certificate only-case|Count cases with excl_surv_dco = 1 in cancer_record_count_dataset|
|**autopsy**|Percentage excluded from survival due to being an incidental finding at autopsy|Count cases with excl_surv_autopsy = 1 in cancer_record_count_dataset|
|**duplicates**|Percentage excluded from survival due to being regarded as a duplicate case in this context, i.e. second, third etc. case for a person within the same entity|Must be taken from the survival file in Stata|