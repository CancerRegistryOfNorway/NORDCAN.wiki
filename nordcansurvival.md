# nordcan survival methods

## Estimation

Age-standardised relative survival was estimated using the Pohar Perme estimator. Age-standardisation was performed by weighting individual observations (Brenner 2004, Rutherford et al (2020)) using external weights as defined below. National general population life-tables stratified by sex, year and age were used in the calculation of expected survival. 

The Stata program stnet was used for calculations. 

## Age groups and weights

The adjusted International Cancer Survival Standards (ICSS) used are described in *Trends in the survival of patients diagnosed with cancer in the Nordic countries 1964–2003 followed up to the end of 2006. Material and methods.*

WARNING:
In Engholm et al (2010), "ICSS 1 Elderly" was named "ICSS 3 Elderly" and "ICSS 3 Young adults" named "ICSS 1 Young adults" in contrast to the original ICSS terms used in Corazziari et al (2004). In NORDCAN we use the naming from the original article: ICCS 1 Elderly (Standard 1), ICSS 2 Little age dependency (Standard 2) and ICSS 3 Young adults (Standard 3). 

For analysis of _five-year calendar periods_, age is grouped into five levels. Three five-level age classifications (Ⅰ–Ⅲ) 
are used for different groups of cancer entities.

To provide estimates for smaller groups, analysis is also performed using _ten-year calendar periods_. Then, the age classifications and weights are collapsed from five to three levels. The grouping into three levels try to make the three level weights as equal as possible. In the table below parentheses are used to show which weights are grouped. 

The same age groups are used for both age-standardised and age-specific analysis. For analyses using 10-year calendar periods the weights for the five-level age groups above were collapsed to three levels by: first combining the two youngest age-groups, second combining the two oldest age-groups.     

## Table of age-groups and weights

| | | | | | description 
|--:|--:|--:| --:|--:|:--| 
|0–49|50–59|60–69|70–79|80–89|Ⅰ. age classification|
|(&nbsp; .12| .17 &nbsp;)| .27 |(&nbsp; .29| .15 &nbsp;)|&nbsp;&nbsp;&nbsp; **ICSS 1. Elderly.**<br>&nbsp;&nbsp;&nbsp;&nbsp;Most sites and summary groups.|
| .36 | (&nbsp; .19  | .22 &nbsp;) |(&nbsp; .16 | .07 &nbsp;) | &nbsp;&nbsp;&nbsp; **ICSS 2. Little age dependency.**<br>&nbsp;&nbsp;&nbsp;&nbsp;Melanoma, cervix, brain, thyroid, soft tissue.| 
|0–29 |30–39 |40–49 |50–69| 70–89|Ⅱ. age classification|
|(&nbsp; .07 |  .13|   .16 &nbsp;) | .41|   .23 | &nbsp;&nbsp;&nbsp; **ICSS 2. Little age dependency.**<br>&nbsp;&nbsp;&nbsp;&nbsp;Bone. 
|.31  |(&nbsp; .21 |  .13 &nbsp;)| (&nbsp; .20| .15 &nbsp;) | &nbsp;&nbsp;&nbsp; **ICSS 3. Young adults.**<br>&nbsp;&nbsp;&nbsp;&nbsp;Testis, Hodgkin lymphoma.|
|0–29 |30–49| 50–69| 70–79| 80–89| Ⅲ. age classification| 
| .31 |   .34 |  (&nbsp; .20 |   .10 |   .05 &nbsp;) | &nbsp;&nbsp;&nbsp; **ICSS 3. Young adults.**<br>&nbsp;&nbsp;&nbsp;&nbsp;Acute lymphatic leukaemias (ALL).|

## Inclusion 

    1. Set of predefined groups of entities
    2. Patients are included with first case of each entity group to be analysed
    3. DCO cases are not included 
    4. Patients 90 years or older are excluded
    5 A. Age standardised estimates: Groups are analysed if minimum 30 patients alive at start with minimum 3 in any one of age-groups used for weighting
    5 B. Age specific estimates: Groups are analysed if minimum 30 patients alive at start in the age-group

### Cut-off in age for survival
The reason why estimates of net survival are restricted to individuals aged <90 years of age is due to net survival being a hypothetical measure; it is defined as survival in the situation where it is not possible to die from causes other than the cancer under study. In addition to their risk of dying from cancer, older individuals have a high probability of dying from other causes, leading to there being very few (if any) individuals still at risk with increasing follow-up time. Therefore, it can be argued that it is not informative to incorporate individuals with a very low probability of being alive into a long-term survival measure. From a technical perspective, when using the Pohar Perme estimator those individuals that do remain alive are weighted by the inverse of their probability of dying from other causes. This means that there are large weights associated with older individuals leading to estimates of net survival becoming unstable with wide confidence intervals. Removing older individuals reduces this problem (Pohar Perme M, de Wreede L C, Manevski D. What is relative survival and what is its role in haematology? Best Pract Res Clin Haematol, 36:101474).

## Definition of follow-up  

### Five-year calendar periods:

1. 5-year survival: *cohort approach* for all but last five-year period for which the *period approach* was used.
2. 10-year survival: *cohort approach* for all but the two final five-year periods: the last five-year period used *period approach*, 
for the second to last five-year period, observations from the third to last period were left-truncated at the start of the last five-year period. 

### Ten-year calendar periods:

1. 5-year survival: *cohort approach* for all but last ten-year period for which the *complete approach* was used.
2. 10-year survival: *cohort approach* for all but last ten-year period for which the *period approach* was used.

## References: 

Stata stnet version version 1.0.8 2020-06-11

https://www.pauldickman.com/software/stnet/

Enzo Coviello, Karri Seppä, Paul W. Dickman, Arun Pokhrel, 2015.
Estimating net survival using a life-table approach,
The Stata Journal, StataCorp LP, vol. 15(1), pages 173-185.
https://doi.org/10.1177%2F1536867X1501500111

The age-standardisation method is described in the article

Mark J. Rutherford, Paul W.Dickman, Enzo Coviello, Paul C. Lambert, 2020.
Estimation of age-standardized net survival, even when age-specific data are sparse
https://doi.org/10.1016/j.canep.2020.101745

An illustration of the age-standardisation method is available at https://www.pauldickman.com/software/strs/age_standardised_net_survival/

Gerda Engholm, Mette Gislum, Freddie Bray & Timo Hakulinen (2010) Trends in the survival of patients diagnosed with cancer in the Nordic countries 1964–2003 followed up to the end of 2006. Material and methods, Acta Oncologica, 49:5, 545-560, https://doi.org/10.3109/02841861003739322

Hermann Brenner, Volker Arndt, Olaf Gefeller, Timo Hakulinen (2004) An alternative approach to age adjustment of cancer survival rates https://doi.org/10.1016/j.ejca.2004.07.007
	


