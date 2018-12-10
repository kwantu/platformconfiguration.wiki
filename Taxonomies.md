Created by Rob Worthington, last modified by Liza Tuliza on Sep 10, 2018 Copied from the Kwantu [wiki](http://w.kwantu.net/display/CON/Taxonomies) to Github 2018-12-10

**Taxonomies are used to manage lists of data.**  Examples include a list of provinces or districts or a list of users on a community.  BetterData uses the following different types of taxonomies:



Type
Description
Example
Search taxonomy
This taxonomy is managed by the platform. It is based on a search that updates the taxonomy as new data matching the search is added
A list of users on a community
A list of application profiles
Manual taxonomy
This taxonomy is managed manually. It may be one or more levels in a hierarchy. When referencing this taxonomy, we may show all levels or reference a specific level (eg level 2)
A list of response options (eg Yes or No)
Dependent taxonomy
This taxonomy is also managed manually. It is also a hierarchy. However, in this case the hierarchy is broken into separate files. This enables the app to read only the data needed, depending on the selection the user made
A list of provinces, districts and wards
How to find a taxonomy to edit it?
Search and manual taxonomies are referenced in the appconfig or community config files.  You can find the taxonomy ID and use an API call to GET the taxonomy file to edit.  Then use a PUT request to update the taxonomy.
Dependent taxonomies are not currently referenced in these config files.  Instead, you must access the data object configuration file.  To do this you must:
Open the appconfig file for the app in which the data object is used (eg http://kwantu8.kwantu.net:8001/kwantu_configs/applicationConfig_ddca9614-3989-4f58-8420-d148ed7a899d:1)
The data object ID is shown near the top of this file (eg in this case - "setId": "risk" - the ID is 'risk' and the version is "version": "1")
Now open the data object config file by placing the data object ID and version into the following URL - http://kwantu10.kwantu.net:8080/exist/rest/db/data/10004/workspace/10004-10002/editor/.feed.entry/config_1_kusumaAnnualSchoolRegistration.entry.atom
In this case we replace kusumaAnnualSchoolRegistration with risk.  In some cases the version may be designated as V1.0 or V1.  In this case we replace config_1_XXX with config_V10_XXX
Now open the data object config file and scroll through it to find the taxonomy you need to work with.  This will be pre-fixed with taxonomy id=  You can search on this to jump through the file to find the taxonomy you need to use
To access the individual taxonomies, you can modify the following URL - http://kwantu8.kwantu.net:8001/kwantu_taxonomies/DistrictTaxonomy_1_kusumaStatesTaxonomy_1_OD
In this case DistrictTaxonomy_1 is the name and version of the second level taxonomy.  kusumaStatesTaxonomy_1 is the name of the first level taxonomy
Joining them both as DistrictTaxonomy_1_kusumaStatesTaxonomy_1_OD (where OD is the ID of the second level taxonomy branch as specified in the first level taxonomy) enables you to access the second level taxonomy
You can then replace OD with an ID for another second level taxonomy to access different levels
You can repeat these process to then access a third level.  For example http://kwantu8.kwantu.net:8001/kwantu_taxonomies/levelthreetaxonomyID_version_leveltwotaxonomyID_version_levelthreecode_levelonetaxonomyID_version_leveltwocode
Where can I find templates on which to base a new taxonomy?
Following are example taxonomy files that we can use:
One level - Taxonomies
Two level - Taxonomies
Three level - Taxonomies
There is also a template file we can use to import multi-level taxonomies - Taxonomies
Default taxonomies
Following are a list of default taxonomies that are widely used





Taxonomy Image of
South African provinces with a 'National', all districts and all municipalities selection option on the list
Purpose

UUID


All provinces including a 'National' option
The ID of province is :
"id": "province",
"uuid": "province"







Districts with " All districts" option (according to user selection)


The ID of district that depends on the above province is :
"id": "district",
"uuid": "district"



Municipalities with " All municipalities " option (according to user selection)
The ID of municipality that depends on the district is :
"id": "municipality",
"uuid": "municipality"









South African provinces without a 'National' , all districts and all municipalities selection option on the list
Purpose
UUID
South African provinces without a 'National' , all districts and all municipalities selection option on the list
Purpose
UUID

All provinces without a "National" option
The ID of province is :
"id": "provinceOnly",
"uuid": "provinceOnly"

All districts without the " all districts " option (according to user selection)
The ID of district that depends on the above province is :
"id": "districtOnly",
"uuid": "districtOnly"

All municipalities without the " all municipalities " option ( according to user selection)

The ID of municipality that depends on the district is :
"id": "localMunicipality",
"uuid": "localMunicipality"