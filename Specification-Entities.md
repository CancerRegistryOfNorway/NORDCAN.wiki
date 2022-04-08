# Entities in NORDCAN
Entities are the cancer sites/groups of cancer sites used in NORDCAN. They are made using ICD10-codes. 

Entities are used both for incidence, prevalence, mortality and survival. Mortality data back in time is less detailed than incidence/prevalence/survival, due to the fact that mortality is coded in ICD6/ICD7/ICD8/ICD9 which are less detailed classifications than ICD10.

For incidence, prevalence and survival, ICD10-codes is set by IARCcrgCheckTools from ICDO3 topography and morphology. 

For mortality, ICD10-codes for earlier years (before ICD10 was used) is converted from ICD6-ICD9. 

## Changes between 8.2 and 9.0

(Dev note: this table was formed manually by pasting the result of `knitr::kable(data.table::fread("https://raw.githubusercontent.com/CancerRegistryOfNorway/NORDCAN/master/specifications/entity_usage_info.csv"))` here)


| entity|entity_description_en                                       |level    |grouping                      | entity_display_order| sex|incidence/prevalence |mortality |survival |
|------:|:-----------------------------------------------------------|:--------|:-----------------------------|--------------------:|---:|:--------------------|:---------|:--------|
|     10|Lip                                                         |level_30 |sub group                     |                    5|   0|TRUE                 |TRUE      |TRUE     |
|     20|Oral Cavity                                                 |level_30 |sub group                     |                    6|   0|TRUE                 |TRUE      |TRUE     |
|     30|Salivary glands                                             |level_30 |sub group                     |                    7|   0|TRUE                 |TRUE      |TRUE     |
|     40|Oropharynx                                                  |level_30 |sub group                     |                    8|   0|TRUE                 |TRUE      |TRUE     |
|     41|Nasopharynx                                                 |level_30 |sub group                     |                    9|   0|TRUE                 |TRUE      |TRUE     |
|     50|Hypopharynx                                                 |level_30 |sub group                     |                   10|   0|TRUE                 |TRUE      |TRUE     |
|     51|Pharynx, ill defined                                        |level_30 |sub group                     |                   11|   0|TRUE                 |TRUE      |TRUE     |
|     60|Oesophagus                                                  |level_30 |both main group and sub group |                   12|   0|TRUE                 |TRUE      |TRUE     |
|     70|Stomach                                                     |level_30 |both main group and sub group |                   13|   0|TRUE                 |TRUE      |TRUE     |
|     80|Small intestine                                             |level_30 |both main group and sub group |                   14|   0|TRUE                 |TRUE      |TRUE     |
|     90|Colon                                                       |level_30 |sub group                     |                   16|   0|TRUE                 |TRUE      |TRUE     |
|    100|Rectum                                                      |level_30 |sub group                     |                   17|   0|TRUE                 |TRUE      |TRUE     |
|    105|Anus and anal canal                                         |level_30 |both main group and sub group |                   18|   0|TRUE                 |TRUE      |TRUE     |
|    110|Liver                                                       |level_30 |both main group and sub group |                   19|   0|TRUE                 |TRUE      |TRUE     |
|    120|Gallbladder                                                 |level_30 |both main group and sub group |                   20|   0|TRUE                 |TRUE      |TRUE     |
|    130|Pancreas                                                    |level_30 |both main group and sub group |                   21|   0|TRUE                 |TRUE      |TRUE     |
|    140|Nasal Cavity, middle ear and sinuses                        |level_30 |both main group and sub group |                   22|   0|TRUE                 |TRUE      |TRUE     |
|    150|Larynx                                                      |level_30 |both main group and sub group |                   23|   0|TRUE                 |TRUE      |TRUE     |
|    160|Lung                                                        |level_30 |both main group and sub group |                   24|   0|TRUE                 |TRUE      |TRUE     |
|    170|Pleura                                                      |level_30 |both main group and sub group |                   25|   0|TRUE                 |TRUE      |TRUE     |
|    180|Breast                                                      |level_30 |both main group and sub group |                   26|   0|TRUE                 |TRUE      |TRUE     |
|    190|Cervix uteri                                                |level_30 |both main group and sub group |                   27|   2|TRUE                 |TRUE      |TRUE     |
|    200|Corpus uteri                                                |level_30 |both main group and sub group |                   28|   2|TRUE                 |TRUE      |TRUE     |
|    210|Uterus, other                                               |level_30 |both main group and sub group |                   29|   2|TRUE                 |TRUE      |TRUE     |
|    220|Ovary and tubes                                             |level_30 |both main group and sub group |                   30|   2|TRUE                 |TRUE      |TRUE     |
|    227|Vulva                                                       |level_30 |sub group                     |                   32|   2|TRUE                 |TRUE      |TRUE     |
|    228|Vagina                                                      |level_30 |sub group                     |                   33|   2|TRUE                 |TRUE      |FALSE    |
|    229|Other female genital organs                                 |level_30 |sub group                     |                   34|   2|TRUE                 |TRUE      |FALSE    |
|    230|Vulva, vagina and other female genital organs               |level_20 |main group                    |                   31|   2|TRUE                 |TRUE      |TRUE     |
|    240|Prostate                                                    |level_30 |both main group and sub group |                   35|   1|TRUE                 |TRUE      |TRUE     |
|    250|Testis                                                      |level_30 |both main group and sub group |                   36|   1|TRUE                 |TRUE      |TRUE     |
|    260|Penis and other male genital organs                         |level_30 |both main group and sub group |                   37|   1|TRUE                 |TRUE      |TRUE     |
|    270|Kidney                                                      |level_30 |both main group and sub group |                   38|   0|TRUE                 |TRUE      |TRUE     |
|    280|Bladder and urinary tract                                   |level_30 |both main group and sub group |                   39|   0|TRUE                 |TRUE      |TRUE     |
|    290|Melanoma of skin                                            |level_30 |both main group and sub group |                   40|   0|TRUE                 |TRUE      |TRUE     |
|    300|Skin, non-melanoma                                          |level_30 |both main group and sub group |                   41|   0|TRUE                 |TRUE      |TRUE     |
|    310|Eye                                                         |level_30 |both main group and sub group |                   42|   0|TRUE                 |TRUE      |TRUE     |
|    315|Endocrine tumors of brain and CNS                           |level_30 |sub group                     |                   49|   0|TRUE                 |TRUE      |FALSE    |
|    316|Meningiomas                                                 |level_30 |sub group                     |                   45|   0|TRUE                 |FALSE     |FALSE    |
|    317|Gliomas                                                     |level_30 |sub group                     |                   46|   0|TRUE                 |FALSE     |FALSE    |
|    318|Nerve sheet tumors                                          |level_30 |sub group                     |                   47|   0|TRUE                 |FALSE     |FALSE    |
|    319|Other brain and CNS                                         |level_30 |sub group                     |                   48|   0|TRUE                 |FALSE     |FALSE    |
|    320|Brain and CNS excluding endocrine tumors                    |level_20 |main group                    |                   44|   0|TRUE                 |TRUE      |TRUE     |
|    321|Brain and CNS including endocrine tumors                    |level_13 |main group                    |                   43|   0|TRUE                 |TRUE      |TRUE     |
|    330|Thyroid                                                     |level_30 |both main group and sub group |                   50|   0|TRUE                 |TRUE      |TRUE     |
|    340|Bone                                                        |level_30 |both main group and sub group |                   51|   0|TRUE                 |TRUE      |TRUE     |
|    350|Soft tissues                                                |level_30 |both main group and sub group |                   52|   0|TRUE                 |TRUE      |TRUE     |
|    360|Non Hodgkin lymphomas                                       |level_30 |main group                    |                   54|   0|TRUE                 |TRUE      |TRUE     |
|    370|Hodgkin lymphomas                                           |level_30 |main group                    |                   55|   0|TRUE                 |TRUE      |TRUE     |
|    380|Multiple myelomas                                           |level_30 |main group                    |                   56|   0|TRUE                 |TRUE      |TRUE     |
|    390|Myelodysplastic syndromes                                   |level_30 |main group                    |                   57|   0|TRUE                 |TRUE      |TRUE     |
|    392|Myeloproliferative diseases                                 |level_30 |main group                    |                   58|   0|TRUE                 |TRUE      |TRUE     |
|    394|Other hematopoietic diseases                                |level_30 |main group                    |                   59|   0|TRUE                 |TRUE      |TRUE     |
|    400|Leukaemias                                                  |level_20 |main group                    |                   60|   0|TRUE                 |TRUE      |TRUE     |
|    401|Acute lymphatic leukaemias                                  |level_30 |main group                    |                   61|   0|TRUE                 |TRUE      |TRUE     |
|    402|Chronic lymphatic leukaemias                                |level_30 |main group                    |                   62|   0|TRUE                 |TRUE      |TRUE     |
|    403|Other and unspecified lymphatic leukaemias                  |level_30 |main group                    |                   63|   0|TRUE                 |TRUE      |TRUE     |
|    404|Acute myeloid leukaemias                                    |level_30 |main group                    |                   64|   0|TRUE                 |TRUE      |TRUE     |
|    405|Chronic myeloid leukaemias                                  |level_30 |main group                    |                   65|   0|TRUE                 |TRUE      |TRUE     |
|    406|Other and unspecified myeloid leukaemia                     |level_30 |main group                    |                   66|   0|TRUE                 |TRUE      |TRUE     |
|    407|Leukaemia, cell unspecified                                 |level_30 |main group                    |                   67|   0|TRUE                 |TRUE      |TRUE     |
|    410|Other specified cancers                                     |level_30 |both main group and sub group |                   68|   0|TRUE                 |TRUE      |TRUE     |
|    420|Other and ill-defined cancers                               |level_30 |both main group and sub group |                   69|   0|TRUE                 |TRUE      |TRUE     |
|    430|Malignant haematopoietic diseases                           |level_13 |main group                    |                   53|   0|TRUE                 |TRUE      |TRUE     |
|    510|Lip, oral cavity and pharynx                                |level_20 |main group                    |                    4|   0|TRUE                 |TRUE      |TRUE     |
|    520|Colorectal                                                  |level_20 |main group                    |                   15|   0|TRUE                 |TRUE      |TRUE     |
|    888|Basal cell carcinoma                                        |level_30 |                              |                   NA|   0|FALSE                |FALSE     |FALSE    |
|    970|All sites but non-melanoma skin cancer, breast and prostate |level_12 |all sites                     |                    3|   0|TRUE                 |TRUE      |TRUE     |
|    980|All sites                                                   |level_10 |all sites                     |                    1|   0|TRUE                 |TRUE      |TRUE     |
|    990|All sites but non-melanoma skin cancer                      |level_11 |all sites                     |                    2|   0|TRUE                 |TRUE      |TRUE     |
|    999|Not included in NORDCAN                                     |level_30 |                              |                   NA|   0|FALSE                |FALSE     |FALSE    |
