[back](https://github.com/kwantu/platformconfiguration/wiki/Support-and-Maintenance-Services-and-Procedures)
## Rest service to update the title of an SDO

_**Note that currently this still requires the path to be inserted into the service. Dynamic path specification will come later**_

```http
https://<hostname>/exist/rest/db/kwantu-resource/_tools/fixSDOtitle.xql?communityId=<communityId>&setId=<setId>&indicatorUUID=<indicatorUUID>$replaceCurrent=<replaceCurrent>&pendingApproved=<pendingApproved>

where:
<hostname> is the server that existdb is running on for the staging: eg. kwantu9data.kwantu.net for staging
<communityId> is the uuid of the community to be migrated.
<setId> is the indicator set ID
<indicatorUUID> is the UUID of the SDO whose title it to be updated
<replaceCurrent> is the boolean flag to confirm that if there is some existing value in the title it should be replaced. (Default if the parameter is not specified is 'false'.)
<pendingApproved> indicates if the data must be read from the pending or the approved model. (Default if the parameter is not specified is approved.)


for example:
https://kwantu.support/exist/rest/db/kwantu-resource/_tools/move_process_from_subprofile_to_root.xq?applicationId=407b6ee2-c682-41e0-a165-e7d9bc566a31&communityId=75b6528e-f7de-4f84-ab22-8428a20e28a1&profileId=ef8fc5c9-c307-4001-aff6-7d586f9fce62&indicatorUUID=field-098135ec-cc61-4af0-b370-df960066943e$replaceCurrent=true&pendingApproved=approved
```

