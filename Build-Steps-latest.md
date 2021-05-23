[back](https://github.com/kwantu/platformconfiguration/wiki/builds)

# Build steps for the latest build

## Build for 4.0.37

**Note: The builds for exist are now taken from staging.kwantu.net and no longer dev.kwantu.net**

0. stop node
1. exist build
2. check for MySQL schema change
3. Run createIndex.xq service for all communities (i.e. without any parameter) "https://kwantu.me/exist/rest/db/kwantu-resource/api/rest/createIndex.xq?communityId=all&limit=false&delete=false"
4. Node build
6. replicate System_Settings document in kwantu_configs bucket 
7. Start node