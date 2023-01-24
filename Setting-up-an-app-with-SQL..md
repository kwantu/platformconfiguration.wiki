# Steps:

1. Create a new database for the app
2. Add a new row in the _community_hubs_ table located in the _mobile1_8 database_
3. Add a new row in the _etl_types_appid_mapping_ table located in the _mobile1_8 database_
4. Run the service `/db/kwantu-resource/etl/couchdbToMySQL/populate_community_to_hubs_mapping.xql`
5. Run the service `/db/kwantu-resource/etl/couchdbToMySQL/prepareTables.xql` with the correct `appId`, `communityId` and `appCode`.
6. Add a new row in the _etl_control_ table located in the _mobile1_8 database_ for the
