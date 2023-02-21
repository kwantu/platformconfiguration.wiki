# Steps:

1. Create a new database for the app

2. Add a new row in the `community_hubs` table located in the _mobile1_8 database_ with the database name and the hub communityId.
 
![image](https://user-images.githubusercontent.com/89082670/219081473-d838c55a-140c-47e1-afb6-23b98fcdbf79.png)

3. Add a new row (if not already present) in the `etl_types_appid_mapping` table located in the _mobile1_8 database_ containing `etl_type = 'mysqlSubprocess'` and the appId.

![image](https://user-images.githubusercontent.com/89082670/219082471-cef7c9ce-3a01-433f-a0ce-d00f6b09c0bf.png)

4. Ensure all data objects for the app contains an sql tag as shown on this page [here](https://github.com/kwantu/platformconfiguration/wiki/etl-for-couchdb-to-MySQL)

![image](https://user-images.githubusercontent.com/89082670/219081853-8093fcf6-d24f-41d3-ad16-05da41ff2d71.png)

5. Update `etl_appcodes` to have an `app_file_precode` (this must match the precode used in the `table_name` inside the data object `<sql/>` tag that looks like this `tableName="PROJ_localAuthSiteReport"`. Here 'PROJ' is the precode).

![image](https://user-images.githubusercontent.com/89082670/219082083-a284fc77-3b98-47aa-a1fe-74b947a57485.png)

6. Run the service `/db/kwantu-resource/etl/couchdbToMySQL/populate_community_to_hubs_mapping.xql`. This will update the `etl_communityid_appid_mapping` table so that it contains all communities that inside `community_hubs`.

7. Run the service `/db/kwantu-resource/etl/couchdbToMySQL/prepareTables.xql` with the correct `appId`, `communityId` and `appCode`. (If this fails then the most likely issue is with dataTypes being missing)

8. Now update the `etl_control` table with a new row for each community (You can use the `/db/kwantu-resource/etl/couchdbToMySQL/insertEtl.xq` service to do this automatically by updating the parameters for the `$hubCommunityId` and `$childrenTitle`. The value of this variable should be the one highlighted yellow in the picture below.)

![image](https://user-images.githubusercontent.com/89082670/219090856-d156f77d-c56e-4e96-8287-3954007782b4.png)


Now the etl should start processing
