[back](https://github.com/kwantu/platformconfiguration/wiki/Support-and-Maintenance-Services-and-Procedures)
## Rest service to publish a configuration for a community to the production server

```http
https://<hostname>/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=<communityId>&env=<destServer>

where:
<hostname> is the server that existdb is running on for the staging: eg. kwantu.support for staging
<communityId> is the uuid of the community to be migrated.
<destServer> is the code for the server to which the configuration must be pushed

for example:
https://kwantu.support/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=051a4973-d2fa-475d-ef66-e80b27c576f0&env=couchp01
```
### The following is a list of server codes to be used.

|Code|Server environment|
|----|-------|
| PROD01 |Production server on kwantu.me|
| EPWPRS |Production server on municipalperformer.com|
| EPWPRSDPW |Production server on EPWP|
