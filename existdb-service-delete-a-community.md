## eXistdb Service: Delete a Community

_**This service allows the central system administrator to delete one or more communities. Note that this is not reversible. If there are not adequate backups before the procedure is run, and there is a mistake data will be lost!**_<br>
### Steps to execute the service:<br>

**Step 1.** Flag the community as deletable.<br>
The first step is to set the community as deletable in the mySQL **`mobile1_8.community`** table. Do this with the following query to prepare the community with id '51000' for deletion. If this has not been set, then the service will not delete the community.
```sql
UPDATE mobile1_8.community SET accesstype = 'delete' WHERE communityId = '51000';
```

**Step 2.** Run te service as a rest service.<br>
Run the service with the correct communityId parameter passed.<br>
```http
https://<hostname>/exist/rest/db/kwantu-resource/rest-services/removeCommunityFromV18.xql?communityId=<communityId>
where:
<hostname> is the server that existdb is running on for the particular installation: eg. kwantu.support
<communityId> is the uuid of the community to be deleted.
for example:
https://kwantu.support/exist/rest/db/kwantu-resource/rest-services/removeCommunityFromV18.xql?communityId=51000
```
