# Translation overview
The below diagram summarizes how spew2synthia translates from [[Record Types|Terminology#record-type]] of [[SPEW.US|Terminology#spewus]] into [[Synthia|Terminology#synthia]] Record Types.

|![SPEW to Synthia](https://docs.google.com/drawings/d/174Wit54P8LzkypAI66R0MegNeikpkHKPasXfnzO6Saw/pub?w=1127&h=881) |
|:---|
|**Figure: SPEW Record Types to Synthia Record Types**|

## SPEW as input
spew2synthia support all 3 categories of [SPEW](http://stat.cmu.edu/~spew) version 1.2.0:
### 1. SPEW.Canada
spew2synthia uses the following Record Types of [[SPEW.Canada|Terminology#spewcanada]] as input:
1. People
2. Households

### 2. SPEW.IPUMS
spew2synthia uses the following Record Types of [[SPEW.IPUMS|Terminology#spewipums]] as input:
1. People
2. Households

### 3. SPEW.US
spew2synthia uses the following [[Record Types|Terminology#record-type]] of [[SPEW.US|Terminology#spewus]] as input:
1. People
2. Households
3. Public schools
4. Private schools 
5. Workplaces


## Synthia as output
Synthia has only one category, U.S. Synthetic Population 2010 Version 1.0. It has 14 Record Types. 

### Supported Synthia Record Types
spew2synthia currently supports only the following Record Types:
1. People
2. Group Quarters People
3. Households 
4. Group Quarters
5. Schools 
6. Workplaces

### Unsupported Synthia Record Types
spew2synthia currently does not support the following Record Types:
1. Age Compare
2. Income Compare
3. Metadata
4. PUMS Housing
5. PUMS Person
6. Race Compare
7. Size Compare
8. Summary Compare

## SPEW.Canada to Synthia
### SPEW.Canada People to Synthia
SPEW.Canada People Record Types are translated into:
- Synthia **People**
- Synthia **Households**

Note that SPEW.Canada Households do not have a direct translation to any Synthia Record Types especially Household Record Type because they lack of information about Household Income (hh_income), Householder Age (hh_age) and Householder Race (hh_race). However some information about Household used in Synthia Household Record Types can be found in SPEW.Canada People. For more details how SPEW.Canada People classified into different Synthia Record Types, see [[SPEW.Canada People to Synthia|SPEW.Canada-People-to-Synthia]].


## SPEW.IPUMS to Synthia
### SPEW.IPUMS People to Synthia
SPEW.IPUMS People Record Types are translated into:
- Synthia **People**
- Synthia **Group Quarters People**
- Synthia **Households**
- Synthia **Group Quarters**

Note that SPEW.IPUMS Households do not have a direct translation to any Synthia Record Types especially Household Record Type because they lack of information about Household Income (hh_income), Householder Age (hh_age) and Householder Race (hh_race). However all information about Household used in Synthia Household Record Types can be found in SPEW.IPUMS People. For more details how SPEW.IPUMS People classified into different Synthia Record Types, see [[SPEW.IPUMS People to Synthia|SPEW.IPUMS-People-to-Synthia]].

## SPEW.US to Synthia
### SPEW.US People to Synthia
SPEW.US People Record Types are translated into:
- Synthia **People**
- Synthia **Group Quarters People**
- Synthia **Households**
- Synthia **Group Quarters**

Note that SPEW.US Households do not have a direct translation to any Synthia Record Types especially Household Record Type because they lack of information about Household Income (hh_income), Householder Age (hh_age) and Householder Race (hh_race). However all information about Household used in Synthia Household Record Types can be found in SPEW.US People. For more details how SPEW.US People classified into different Synthia Record Types, see [[SPEW.US People to Synthia|SPEW.US-People-to-Synthia]]. 

### SPEW.US Schools to Synthia
SPEW.US Public and Private School Record Types are translated into:
- Synthia **Schools**

### SPEW.US Workplaces to Synthia
SPEW.US Workplace Record Types are translated into:
- Synthia **Workplaces**