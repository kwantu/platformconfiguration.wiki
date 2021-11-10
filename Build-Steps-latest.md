[back](https://github.com/kwantu/platformconfiguration/wiki/builds)

# Build steps for the latest build

## Build for 4.0.37

**Note: The builds for exist are now taken from staging.kwantu.net and no longer dev.kwantu.net**

0. stop node
1. exist build
2. check for MySQL schema change
3. Run createIndex.xq service for all communities (i.e. without any parameter) 
4. Node build
6. replicate System_Settings document in kwantu_configs bucket 
7. Start node

--------------------------------

## Build for 4.0.39

1. Drop constraint on mysql user_.mobile
2. Replicate System_Settings in kwantu_configs
3. Exist build
4. Node build
5. create kwantu_media database
6. Make sure ngnix file size is 200m - for video upload capability where required
7. Taxonomy replication

### Specific for DESTEA

1. Make sure DESTEA Incentive users are changed to mobile as username

### Specific for EPWP to deal with biometrics

1. EPWPMonthlyAttendanceBulkUpload (v1)
2. EPWPMonthlyEmploymentPerLocality (v2)
3. EPWPLocality (v2)
4. Taxonomy replication
5. Config build

--------------------------------

## Build for 4.0.40

1. MySQL schema sync
2. eXist build
3. Replication System_Settings, nodeResult_chart4_template
4. Community config builds as needed
5. Node build

--------------------------------


## Build for 4.0.43

1. MySQL schema sync
2. eXist build
3. Node build
4. Community config builds: for all the updated forms
5. Run the following processes for each community
> Run reindex for the community
> Update the historical forms for EPWPMonthlyAttendanceBulkUpload version 1
> Update the historical forms for EPWPMonthlyEmploymentPerLocality version 2
> Update the historical forms for EPWPLocality version 2
> Update the historical forms for EPWPMonthlyProgressSummary version 1
> Update the historical forms for EPWPDailyAttendance version 1
> Update the historical forms for EPWPDailyAttendanceReview version 1
6. Upload the latest version of the EPWPRS Biometrics App to the google play store, and the huawai store
7. Make sure that the SMS engine works


--------------------------------

