# Steps:

1. Create a new database for the app
2. Add a new row in the `community_hubs` table located in the _mobile1_8 database_ with the database name and the hub communityId.
3. Add a new row in the `etl_types_appid_mapping` table located in the _mobile1_8 database_ containing `etl_type = 'mySqlSubprocess'` and the appId.
4. Ensure all data objects for the app contains an sql tag as shown on this page [here](https://github.com/kwantu/platformconfiguration/wiki/etl-for-couchdb-to-MySQL)
5. Update `etl_appcodes` to have an `app_file_precode` (this must match the precode used in the `table_name` inside the data object `<sql/>` tag that looks like this `tableName="PROJ_localAuthSiteReport"`. Here 'PROJ' is the precode).
6. Run the service `/db/kwantu-resource/etl/couchdbToMySQL/populate_community_to_hubs_mapping.xql`. This will update the `etl_communityid_appid_mapping` table so that it contains all communities that inside `community_hubs`.
7. Run the service `/db/kwantu-resource/etl/couchdbToMySQL/prepareTables.xql` with the correct `appId`, `communityId` and `appCode`.
8. Now update the `etl_control` table with a new row for each community (You can use the `/db/kwantu-resource/etl/couchdbToMySQL/insertEtl.xq` service to do this automatically by updating the parameters for the `$hubCommunityId` and `$childrenTitle`)
