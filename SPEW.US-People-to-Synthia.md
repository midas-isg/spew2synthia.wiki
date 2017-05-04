# SPEW.US People to Synthia People and Households
[SPEW.US People version 1.2.0](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-person-file-format) contains not only full person information but also full housing information. As a result, SPEW.US People were translated into Synthia [People](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-person-file-format) and [Households](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-household-file-format). Note that even if people indicate that they live in group quarters in the census, SPEW loses that information and puts them in a household.

**Table: SPEW.US Person variables that can be used without any translation to Synthia Person and Household variables**

NOTE: There are duplicate variables in SPEW.US Person so that the rows of the below table are ordered by the exact order of the columns of SPEW.US Person files for identification.

|[SPEW.US Person](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-person-file-format) variable (source)|[Synthia Person](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-person-file-format) variable (destination)|[Synthia Household](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-household-file-format) variable (destination)
|:---|:---|:---
|RT||
|TYPE|(not used however TYPE can classify the record into People or Group Quarters People)|(not used however TYPE can classify the record into Households or Group Quarters)
|SERIALNO|serialno|serialno
|puma_id||
|HINCP||hh_income
|NP||hh_size
|place_id|stcotrbg|stcotrbg
|SYNTHETIC_HID|sp_hh_id|sp_id
|longitude||longitude
|latitude||latitude
|RT||
|puma_id||
|ST||
|SEX|sex|
|AGEP|age|hh_age
|SCH||
|SCHG||
|RELP|relate|(only the record with RELP=0 (Reference person) is used to translate into Households. The rests are ignored)
|HISP||
|ESR||
|PINCP||
|NATIVITY||
|OCCP||
|POBP||
|RAC1P|race|hh_race
|SYNTHETIC_PID|sp_id|
|school_id|sp_school_id|
|workplace_id|sp_work_id|

For the Synthia Person sporder variable, there is no information in SPEW.US to be able to translate to the variable so that the tool has to generate it as the table below.

**Table: the Synthia variable required generation**

|[Synthia Person](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-person-file-format) variable (destination)|Translation
|:--|:--
|sporder|starting from 1 and counting up for people who live in the same household (the same SYNTHETIC_HID)

