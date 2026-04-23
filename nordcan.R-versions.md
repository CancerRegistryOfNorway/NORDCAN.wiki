# nordcan.R-versions

## nordcan_9.0_1.0
**Released:** November 27th, 2020

First version to serve NORDCAN 2.0. Several updates on both entities and methods. 

## nordcan_9.1_1.1
**Released:** May 28th, 2021

**Changes from previous version:**

 * Changes to the layout of the script 
 * A few more global settings are added. 
 * The call for data for life table (https://github.com/CancerRegistryOfNorway/NORDCAN/wiki/Call-for-data-Survival) has one change: age should be at least 0-99, not 0-90 as the old version said. 
 * 10-year survival for breast and prostate is now included
 * There has been a small change in the conversion of ICD9 = 154. It was previously mapped to C21 and grouped with the entity “Other specified cancers” but is now mapped to C20 and included in the rectal cancer and colorectal cancer entities. 
 * Cancer cases and cancer deaths without place of residence (impossible to put in a specific region) should, according to the call for data, be coded with top region (country code) in the raw data. In the previous version, these cases were not included in the total numbers of the country. They are included now, so the total count for the whole country is slightly higher than the sum of the count for the regions, and will also give slightly higher numbers when comparing with the previous version. 

## nordcan_9.2_1.2
**Released:** April 8th, 2022

**Changes from previous version:**

 * General updates to packages and script to keep it up-to-date
 * Removed entity 431-456, as these were not used and the NORDCAN-group did not want to keep these
 * Added entity 105 - Anus and anal canal and entity 400 - Leukaemias
 * Added survival for entity 105 and 400, as well as for entity 227 - Vulva
 * Added '6' (pseudomyxoma) as a valid value for the variable "beh" (behavior)
 * Added the validation and inclusion of the population projection file to the zip-file to be sent to IARC, and updated the description on format and valid columns for this file

## nordcan_9.3_1.3
**Released:** May 3rd, 2023

* General updates to packages and script to keep it up-to-date
* Removed C94.6 from entity 400 (Leukaemias)
* Added age specific survival
* Added age specific predictions
* Added quality tables for incidence/mortality/prevalence

## nordcan_9.4_1.4
**Released:** April 29th, 2024

* Changes to the calculation of prevalence. It now calculates prevalence by current age instead of prevalence by age at diagnosis. 

## nordcan_9.5_1.5
**Released:** April 4th, 2025

* General updates to packages and script to keep it up-to-date 

## nordcan_9.6_1.6
**Released:** April 24th, 2026

* General updates to packages and script to keep it up-to-date 

