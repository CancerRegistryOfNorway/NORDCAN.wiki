# Entitites in NORDCAN
Entities are the cancer sites/groups of cancer sites used in NORDCAN. They are made using ICD10-codes. 

Entities are used both for incidence, prevalence, mortality and survival. Mortality data back in time is less detailed than incidence/prevalence/survival, due to the fact that mortality is coded in ICD6/ICD7/ICD8/ICD9 which are less detailed classifications than ICD10.

For incidence, prevalence and survival, ICD10-codes is set by IARCcrgCheckTools from ICDO3 topography and morphology. 

For mortality, ICD10-codes for earlier years (before ICD10 was used) is converted from ICD6-ICD9. 

## Changes between 8.2 and 9.0

|entity |description_en                                                    |in_8.2 |in_9.0 |comment                                             |
|:------|:-----------------------------------------------------------------|:------|:------|:---------------------------------------------------|
|10     |Lip                                                               |Yes    |Yes    |NA                                                  |
|20     |Oral Cavity                                                       |Yes    |Yes    |NA                                                  |
|30     |Salivary glands                                                   |Yes    |Yes    |NA                                                  |
|40     |Oropharynx                                                        |Yes    |Yes    |NA                                                  |
|41     |Nasopharynx                                                       |Yes    |Yes    |NA                                                  |
|50     |Hypopharynx                                                       |Yes    |Yes    |NA                                                  |
|51     |Pharynx, ill defined                                              |Yes    |Yes    |NA                                                  |
|60     |Oesophagus                                                        |Yes    |Yes    |NA                                                  |
|70     |Stomach                                                           |Yes    |Yes    |NA                                                  |
|80     |Small intestine                                                   |Yes    |Yes    |NA                                                  |
|90     |Colon                                                             |Yes    |Yes    |NA                                                  |
|100    |Rectum                                                            |Partly |Yes    |Anal cancer (C21) is removed from this group in 9.0 |
|110    |Liver                                                             |Yes    |Yes    |NA                                                  |
|120    |Gallbladder                                                       |Yes    |Yes    |NA                                                  |
|130    |Pancreas                                                          |Yes    |Yes    |NA                                                  |
|140    |Nasal Cavity, middle ear and sinuses                              |Yes    |Yes    |NA                                                  |
|150    |Larynx                                                            |Yes    |Yes    |NA                                                  |
|160    |Lung                                                              |Yes    |Yes    |NA                                                  |
|170    |Pleura                                                            |Yes    |Yes    |NA                                                  |
|180    |Breast                                                            |Yes    |Yes    |NA                                                  |
|190    |Cervix uteri                                                      |Yes    |Yes    |NA                                                  |
|200    |Corpus uteri                                                      |Yes    |Yes    |NA                                                  |
|210    |Uterus, other                                                     |Yes    |Yes    |NA                                                  |
|220    |Ovary and tubes                                                   |Yes    |Yes    |NA                                                  |
|227    |Vulva                                                             |No     |Yes    |NA                                                  |
|228    |Vagina                                                            |No     |Yes    |NA                                                  |
|229    |Other female genital organs                                       |No     |Yes    |NA                                                  |
|230    |Vulva, vagina and other female genital organs                     |Yes    |Yes    |NA                                                  |
|240    |Prostate                                                          |Yes    |Yes    |NA                                                  |
|250    |Testis                                                            |Yes    |Yes    |NA                                                  |
|260    |Penis and other male genital organs                               |Yes    |Yes    |NA                                                  |
|270    |Kidney                                                            |Yes    |Yes    |NA                                                  |
|280    |Bladder and urinary tract                                         |Yes    |Yes    |NA                                                  |
|290    |Melanoma of skin                                                  |Yes    |Yes    |NA                                                  |
|300    |Skin, non-melanoma                                                |Yes    |Yes    |NA                                                  |
|310    |Eye                                                               |Yes    |Yes    |NA                                                  |
|316    |Meningeomas                                                       |No     |Yes    |NA                                                  |
|317    |Gliomas                                                           |No     |Yes    |NA                                                  |
|318    |Nerve sheet tumors                                                |No     |No     |NA                                                  |
|319    |Other brain and CNS                                               |No     |Yes    |NA                                                  |
|320    |Brain and CNS                                                     |Yes    |Yes    |NA                                                  |
|330    |Thyroid                                                           |Yes    |Yes    |NA                                                  |
|340    |Bone                                                              |Yes    |Yes    |NA                                                  |
|350    |Soft tissues                                                      |Yes    |Yes    |NA                                                  |
|360    |Non Hodgkin lymphomas                                             |Yes    |Yes    |C880 is moved here in 9.0                           |
|370    |Hodgkin lymphomas                                                 |Yes    |Yes    |NA                                                  |
|380    |Multiple myelomas                                                 |Yes    |Yes    |NA                                                  |
|390    |Myelodysplastic syndromes                                         |Yes    |Yes    |NA                                                  |
|392    |Myeloproliferative diseases                                       |Yes    |Yes    |NA                                                  |
|394    |Other hematopoietic diseases                                      |Yes    |Yes    |C88.0 is removed from here in 9.0                   |
|401    |Acute lymphatic leukaemias                                        |Yes    |Yes    |NA                                                  |
|402    |Chronic lymphatic leukaemias                                      |Yes    |Yes    |NA                                                  |
|403    |Other and unspecified lymphatic leukaemias                        |Yes    |Yes    |NA                                                  |
|404    |Acute myeloid leukaemias                                          |Yes    |Yes    |NA                                                  |
|405    |Chronic myeloid leukaemias                                        |Yes    |Yes    |NA                                                  |
|406    |Other and unspecified myeloid leukaemia                           |Yes    |Yes    |NA                                                  |
|407    |Leukaemia, cell unspecified                                       |Yes    |Yes    |NA                                                  |
|410    |Other specified cancers                                           |Partly |Yes    |Anal cancer (C21) is put into this group in 9.0     |
|420    |Other and ill-defined cancers                                     |Yes    |Yes    |NA                                                  |
|430    |Malignant haematopoietic diseases                                 |Yes    |Yes    |NA                                                  |
|431    |Non Hodgkin lymphoma NOS                                          |No     |Yes    |NA                                                  |
|434    |Classical Hodgkin lymphoma                                        |No     |Yes    |NA                                                  |
|435    |Chronic lymphocytic leukaemia/small lymphocytic lymphoma          |No     |Yes    |NA                                                  |
|436    |Immunoproliferative diseases                                      |No     |Yes    |NA                                                  |
|437    |Mantle cell/centrocytic                                           |No     |Yes    |NA                                                  |
|438    |Follicular B lymphoma                                             |No     |Yes    |NA                                                  |
|439    |Diffuse B lymphoma                                                |No     |Yes    |NA                                                  |
|440    |Burkitt's lymphoma                                                |No     |Yes    |NA                                                  |
|441    |Marginal zone lymphoma                                            |No     |Yes    |NA                                                  |
|442    |T lymphoma cutenaeous                                             |No     |Yes    |NA                                                  |
|443    |Other T cell lymphomas                                            |No     |Yes    |NA                                                  |
|444    |Lymphoblastic lymphoma/Acute (precursor cell) lymphatic leukaemia |No     |Yes    |NA                                                  |
|445    |Plasma cell neoplasms                                             |No     |Yes    |NA                                                  |
|446    |Mature B cell leukaemia                                           |No     |Yes    |NA                                                  |
|448    |Lymphatic leukaemia, NOS                                          |No     |Yes    |NA                                                  |
|449    |Leukaemia, NOS                                                    |No     |Yes    |NA                                                  |
|450    |Myeloid leukaemia, NOS                                            |No     |Yes    |NA                                                  |
|451    |Acute myeloid leukaemia                                           |No     |Yes    |NA                                                  |
|452    |Myeloproliferative neoplasms                                      |No     |Yes    |NA                                                  |
|453    |Myelodysplastic syndrome                                          |No     |Yes    |NA                                                  |
|454    |Myelodysplastic/myeloproliferative neoplasms NOS                  |No     |Yes    |NA                                                  |
|455    |Other and unscpecified lymphomas                                  |No     |Yes    |NA                                                  |
|456    |Other and unspecified leukaemias                                  |No     |Yes    |NA                                                  |
|510    |Lip, oral cavity and pharynx                                      |Yes    |Yes    |NA                                                  |
|520    |Colorectal                                                        |Partly |Yes    |Anal cancer (C21) is removed from this group in 9.0 |
|888    |Basal cell carcinoma                                              |Yes    |Yes    |NA                                                  |
|970    |All sites but non-melanoma skin cancer, breast and prostate       |Yes    |Yes    |NA                                                  |
|980    |All sites                                                         |Yes    |Yes    |NA                                                  |
|990    |All sites but non-melanoma skin cancer                            |Yes    |Yes    |NA                                                  |
|999    |Not included in NORDCAN                                           |Yes    |Yes    |NA                                                  |