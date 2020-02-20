# Functionality of the incidence module

## End result
The end result of the incidence module should look like this:  

![country_incidence_cases](https://github.com/CancerRegistryOfNorway/NORDCAN/blob/master/images/country_incidence_cases.png)

## Key to understand end result
| ﻿"Variable name" | Description | How |
|-------------------|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| per | first year of 5-year period | Last year of follow up is the last year of the last 5-year period. First year of each period could be calculated from that, or given manually in the program each time |
| sex | sex of patients | Use values from variable sex from Incidence-file |
| entity | See Entities (link will come soon) | Use values from variable Entity from Incidence-file |
| geo | See [Regions](https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Regions) | Use values from variable Region from Incidence-file |
| cases | number of cases for that sex, entity, period and country/region | Count number of cases for each combination of Period, sex, Entity and Region |
| MV_percent_round | percentage of cases morphologically verified | Use boD. Calculate cases with boD = 5, 6 or 7/total number of cases. Give as percent. |
| DCO_percent_round | percentage of cases with DCO as basis | Use boD. Calculate cases with boD = 0/total number of cases. Give as percent. |
| mi_percent_round | mortality-to-incidence ratio |  |
