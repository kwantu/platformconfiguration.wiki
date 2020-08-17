[back]()

# Data migration issues for EPWP to version 4.0.25
Page documenting the actions to be taken for data migration purposes.

1. Migrate and fix the kwantuObjectId that is in the incorrect sequence


2. Update the data structure for the Apex role assignment
For each community execute the following service. (Note that due to the time that it takes to 
```
https://staging.kwantu.net/exist/rest/db/kwantu-resource/_tools/insertNewFieldIntoAllSDO.xql?communityId=962dd628-36b5-4a41-b959-a6e8827b6a7e&setId=EPWPApexPublicbodyAuthorisers&setId_version=1
```