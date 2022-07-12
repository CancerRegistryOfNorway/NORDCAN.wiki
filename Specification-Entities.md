# Entities in NORDCAN
Entities are the cancer sites/groups of cancer sites used in NORDCAN. They are made using ICD10-codes. 

Entities are used both for incidence, prevalence, mortality and survival. Mortality data back in time is less detailed than incidence/prevalence/survival, due to the fact that mortality is coded in ICD6/ICD7/ICD8/ICD9 which are less detailed classifications than ICD10.

For incidence, prevalence and survival, ICD10-codes is set by IARCcrgCheckTools from ICDO3 topography and morphology. 

For mortality, ICD10-codes for earlier years (before ICD10 was used) is converted from ICD6-ICD9. 

An overview of the entities can be found at https://metadata.kreftregisteret.no/variables/detail/814?tabIndex=4

Please contact the NRODCAN secretariat at sla@kreftregisteret.no for information if you need details on changes to entities between versions. You can also find some information here: https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/nordcan.R-versions