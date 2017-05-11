# Translation overview
The diagram below summarizes how Spew2synthia translates from [[Record Types|Terminology#record-type]] of [[SPEW.US|Terminology#spewus]] into [[Synthia|Terminology#synthia]] Record Types.

|![SPEW to Synthia](https://docs.google.com/drawings/d/174Wit54P8LzkypAI66R0MegNeikpkHKPasXfnzO6Saw/pub?w=1127&h=881) |
|:---|
|**Figure: SPEW Record Types to Synthia Record Types**|

## SPEW as input
Spew2synthia supports all 3 categories of [SPEW](http://stat.cmu.edu/~spew) version [1.2.0](http://stat.cmu.edu/~spew/assets/spew_documentation.pdf):
### 1. SPEW.Canada
Spew2synthia uses the following Record Types of [[SPEW.Canada|Terminology#spewcanada]] as input:
1. [People](https://github.com/midas-isg/data-format-repository/wiki/SPEW.Canada-file-formats#spewcanada-person-file-format)
2. [Households](https://github.com/midas-isg/data-format-repository/wiki/SPEW.Canada-file-formats#spewcanada-household-file-format)

### 2. SPEW.IPUMS
Spew2synthia uses the following Record Types of [[SPEW.IPUMS|Terminology#spewipums]] as input:
1. [People](https://github.com/midas-isg/data-format-repository/wiki/SPEW.IPUMS-File-formats#spewipums-person-format)
2. [Households](https://github.com/midas-isg/data-format-repository/wiki/SPEW.IPUMS-File-formats#spewipums-household-format)

### 3. SPEW.US
Spew2synthia uses the following Record Types of [[SPEW.US|Terminology#spewus]] as input:
1. [People](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-person-file-format)
2. [Households](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-household-file)
3. Public [schools](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-school-file-format)
4. Private [schools](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-school-file-format) 
5. [Workplaces](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-workplace-file-format)


## Synthia as output
Synthia has only one type of output -- U.S. Synthetic Population 2010 Version 1.0. It has 14 Record Types. 

### Supported Synthia Record Types
Spew2synthia supports only the following Record Types:
1. [People](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-person-file-format)
2. [Group Quarters People](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-group-quarters-people-file-format)
3. [Households](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-household-file-format) 
4. [Group Quarters](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-group-quarters-file-format)
5. [Schools](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-school-file-format) 
6. [Workplaces](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-workplace-file-format)

### Unsupported Synthia Record Types
Spew2synthia does not output the following Record Types:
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

Note that SPEW.Canada Households do not have a direct translation to any Synthia Record Types especially Household Record Type because they lack of information about Household Income (hh_income), Householder Age (hh_age) and Householder Race (hh_race). However some information about Household used in Synthia Household Record Types can be found in SPEW.Canada People. For more details how SPEW.Canada People classified and translated into different Synthia Record Types, see [[SPEW.Canada People to Synthia|SPEW.Canada-People-to-Synthia]].


## SPEW.IPUMS to Synthia
### SPEW.IPUMS People to Synthia
SPEW.IPUMS People Record Types are translated into:
- Synthia **People**
- Synthia **Group Quarters People**
- Synthia **Households**
- Synthia **Group Quarters**

Note that SPEW.IPUMS Households does not have a direct translation to any Synthia Record Types especially Household Record Type because they lack of information about Household Income (hh_income), Householder Age (hh_age) and Householder Race (hh_race). However all information about Household used in Synthia Household Record Types can be found in SPEW.IPUMS People. For more details how SPEW.IPUMS People classified and translated into different Synthia Record Types, see [[SPEW.IPUMS People to Synthia|SPEW.IPUMS-People-to-Synthia]].

## SPEW.US to Synthia
### SPEW.US People to Synthia
SPEW.US People Record Types are translated into:
- Synthia **People**
- Synthia **Group Quarters People**
- Synthia **Households**
- Synthia **Group Quarters**

Note that SPEW.US Households does not have a direct translation to any Synthia Record Types especially Household Record Type because they lack of information about Household Income (hh_income), Householder Age (hh_age) and Householder Race (hh_race). However all information about Household used in Synthia Household Record Types can be found in SPEW.US People. For more details how SPEW.US People are classified and translated into different Synthia Record Types, see [[SPEW.US People to Synthia|SPEW.US-People-to-Synthia]].

### SPEW.US Schools to Synthia
SPEW.US Public and Private School Record Types are translated into:
- Synthia **Schools**

For more details how SPEW.US Public and Private Schools are translated into Synthia Record Types, see [[SPEW.US Schools to Synthia|SPEW.US-Schools-and-Workplaces-to-Synthia#spewus-schools-to-synthia-schools]].

### SPEW.US Workplaces to Synthia
SPEW.US Workplace Record Types are translated into:
- Synthia **Workplaces**

For more details how SPEW.US Workplaces are translated into Synthia Record Types, see [[SPEW.US Workplaces to Synthia|SPEW.US-Schools-and-Workplaces-to-Synthia#spewus-workplaces-to-synthia-workplaces]].
