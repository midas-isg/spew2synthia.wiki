# SPEW.US Schools to Synthia Schools
[SPEW.US Public and Private School Record Types version 1.2.0](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-school-file-format) were translated into [Synthia Schools Record Types](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-school-file-format).

**Table: SPEW.US Public and Private School variables that can be used without any translation to Synthia School variables**

|SPEW.US Public School variable|SPEW.US Private School variable|Synthia School variable
|:---|:---|:---
|(blank column name)|(blank column name)|
|School|School|name
|ID|ID|sp_id
|CoNo|CoNo|county
|StNo|StNo|stabbr
|Long|(no Long column for private school)|longitude
|Lat|(no Long column for private school)|latitude
|Low|Low|
|High|High|
|Students|Students|total

The following Synthia variables were translated as blank value:
- address
- city
- zipcode
- zip4
- nces_id
- prek
- kinder
- gr01_gr12
- ungraded
- source
- stco

# SPEW.US Workplaces to Synthia Workplaces
[SPEW.US Workplace Record Type version 1.2.0](https://github.com/midas-isg/data-format-repository/wiki/SPEW.US-File-Formats#spewus-workplace-file-format) were translated into [Synthia Workplace Record Type](https://github.com/midas-isg/data-format-repository/wiki/Synthia-File-Formats#synthia-workplace-file-format).

**Table: SPEW.US Workplace variables that can be used without any translation to Synthia Workplace Record Type**

|SPEW.US Workplace variable|Synthia Workplace variable
|:---|:---
|(blank column name)|
|workplace_id|sp_id
|stcotr|
|employees|workers
|placed|
|wkb_geometry|(see the translation below. Note: the wkb_geometry variable is a point in a two-dimensional geographic [coordinate reference system](https://en.wikipedia.org/wiki/Spatial_reference_system) represented in [WKB](https://en.wikipedia.org/wiki/Well-known_text#Well-known_binary) encoded in [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal))

**Table: the Synthia variables required translation**

|Synthia Workplace variable|Translation
|:--|:--
|latitude|the latitude decoded from the wkb_geometry variable 
|longitude|the longitude decoded from the wkb_geometry variable


