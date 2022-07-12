# Quality tables
The aim of the quality tables is to give information on number of included/excluded cases in NORDCAN, and the reasons for exclusion. 

## Quality tables for incidence, prevalence and mortality
### General overview table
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

## Quality table for survival
Filename: nordcan_statistics_survival_quality_for_[country]_by_sex_entity_period_5