We recommend that you always create new communities on your staging server.  This enables you to complete adoption of apps and other set up tasks without affecting your users.  Once you are ready to publish your community to your production server, follow these steps:

1. Create mysql entry in "communities" table.
2. Create entry in "user_roles_map" table for the new community to give access to Kwantu Administrator (user id 38)
3. Update user_table for user 38 and set buildAccess = 0 (This helps to give correct permissions on the database when user logins first time)
4. Run /db/kwantu-resource/api/rest/createIndex service by passing parameter    communityId=<NEW_COM_ID>

```http
https://<hostname>/exist/rest/db/kwantu-resource/api/rest/createIndex?communityId=<communityId>
where:
<hostname> is the server that existdb is running on for the particular installation: eg. kwantu.me for production
<communityId> is the uuid of the community to be migrated.
for example:
https://kwantu.me/exist/rest/db/kwantu-resource/api/rest/createIndex?communityId=10000
```
5. Run publishCommunity to push configuration to production server from the staging server containing the initial configuration. [See here for technical details](https://github.com/kwantu/platformconfiguration/wiki/Service-to-publish-configuration-for-a-community-to-the-production-server)

```http
https://<hostname>/exist/rest/db/kwantu-resource/api/rest/createIndex?communityId=<communityId>
where:
<hostname> is the server that existdb is running on for the particular installation: eg. kwantu.me for production
<communityId> is the uuid of the community to be migrated.
for example:
https://kwantu.me/exist/rest/db/kwantu-resource/api/rest/createIndex?communityId=10000
```
https://kwantu.support/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=051a4973-d2fa-475d-ef66-e80b27c576f0&env=couchp01