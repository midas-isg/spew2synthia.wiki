# Issues of SPEW.US version 1.2.0 with PHIL


The below diagram summarizes The issues of translation of [[Record Types|Terminology#record-type]] from [[SPEW.US|Terminology#spewus]] into [[Synthia|Terminology#synthia]] to be used by [[PHIL|Terminology#phil]].


|![SPEW.US to Synthia](https://docs.google.com/drawings/d/15LWybiXv2XNz0W4Sxaqwe4RmKTRfyb1QZK3XErNiwuE/pub?w=1413&h=255) <img align="right" src="https://docs.google.com/drawings/d/1Cl1WBoctX2XD52yoitW3g8V2yO8tM-IV23LupByJhHI/pub?w=410&h=110">|
|:---|
|**Figure: Issues of SPEW.US Record Types to Synthia Record Types to be used by PHIL**|


## SPEW.US People to Synthia
[SPEW.US People](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-person-file-format) Record Types are translated into:

|Synthia|Status
|:---|:---
|[People](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-person-file-format)|Improvable: SPEW.US lacks of **block group** information but this is acceptable for PHIL.
|[Group Quarters People](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-group-quarters-people-file-format)|Improvable: SPEW.US does not classify **people who live in a Group Quarters unit** from people who live in a household but this is acceptable for PHIL.
|[Households](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-household-file-format)|Improvable: SPEW.US lacks of **block group** information but this is acceptable for PHIL.
|[Group Quarters](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-group-quarters-file-format)|Improvable: SPEW.US puts **Group Quarters units** as households but this is acceptable for PHIL.

For more details how SPEW.US People are classified and translated into different Synthia Record Types, see [[SPEW.US People to Synthia|SPEW.US-People-to-Synthia]].

## SPEW.US Schools to Synthia
SPEW.US Public and Private School Record Types are translated into:

|Synthia|Status
|:---|:---
|[Schools](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-school-file-format)|Improvable: SPEW.US Private Schools lack of geographic information but this is acceptable for PHIL. PHIL does not use any of school address, number of students in different levels, NCES information, and state + county FIPS code at all so that their values can be empty.

For more details how SPEW.US Public and Private Schools are translated into Synthia Record Types, see [[SPEW.US Schools to Synthia|SPEW.US-Schools-and-Workplaces-to-Synthia#spewus-schools-to-synthia-schools]].

## SPEW.US Workplaces to Synthia
SPEW.US Workplace Record Types are translated into:

|Synthia|Status
|:---|:---
|[Workplaces](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-workplace-file-format)|Satisfactory

For more details how SPEW.US Workplaces are translated into Synthia Record Types, see [[SPEW.US Workplaces to Synthia|SPEW.US-Schools-and-Workplaces-to-Synthia#spewus-workplaces-to-synthia-workplaces]].

We are tracking the issues at [SPEW/SDS Translator Issues List](https://docs.google.com/document/d/1DqYZLGccCx-ivIZelpU3hRHm80NO_okmPYYNlSAth7g)