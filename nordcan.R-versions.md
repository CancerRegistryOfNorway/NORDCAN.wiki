# nordcan.R-versions and changes between versions

## nordcan_9.0_1.0
**Released:** November 27th, 2020.

## nordcan_9.1_1.1
**Released:** May 28th, 2021.

**Changes from previous version:**
* Changes to the layout of the script 
* A few more global settings are added. 
* The call for data for life table (https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Call-for-data-Survival) has one change: age should be at least 0-99, not 0-90 as the old version said. 
* 10-year survival for breast and prostate is now included
* There has been a small change in the conversion of ICD9 = 154. It was previously mapped to C21 and grouped with the entity “Other specified cancers” but is now mapped to C20 and included in the rectal cancer and colorectal cancer entities. 
* Cancer cases and cancer deaths without place of residence (impossible to put in a specific region) should, according to the call for data, be coded with top region (country code) in the raw data. In the previous version, these cases were not included in the total numbers of the country. They are included now, so the total count for the whole country is slightly higher than the sum of the count for the regions, and will also give slightly higher numbers when comparing with the previous version. 

## nordcan_9.2_1.2
**Released:** xx, 2022.
