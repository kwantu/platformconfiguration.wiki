## eXistdb Service: Delete a Community
<br>
_**This service allows the central system administrator to delete one or more communities. Note that this is not reversible. If there are not adequate backups before the procedure is run, and there is a mistake data will be lost!**_

### Steps to execute the service:

<br>
**Step 1.** The first step is to set the community as deletable in the mySQL **`mobile1_8.community`** table. Do this with the following query to prepare the community with id '51000' for deletion. If this has not been set, then the service will not delete the community.
```sql
UPDATE community SET accesstype = 'delete' WHERE communityId = '51000';
```
<br>
**Step 2.** 