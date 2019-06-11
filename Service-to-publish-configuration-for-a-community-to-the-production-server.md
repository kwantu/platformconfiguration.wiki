[back](https://github.com/kwantu/platformconfiguration/wiki/Support-and-Maintenance-Services-and-Procedures)
## Rest service to publish a configuration for a community to the production server

```http
https://<hostname>/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=<communityId>&env=<destServer>

where:
<hostname> is the server that existdb is running on for the staging: eg. kwantu9data.kwantu.net for staging
<communityId> is the uuid of the community to be migrated.
<destServer> is the code for the server to which the configuration must be pushed

for example:
http://kwantu9data.kwantu.net:8080/exist/rest/db/kwantu-resource/api/rest/publishCommunityConfiguration.xq?communityId=051a4973-d2fa-475d-ef66-e80b27c576f0&env=couchp01
```
### The following is a list of server codes to be used.

|Code|Server environment|
|----|-------|
| PROD01 | Kwantu live server (https://kwantu.me) |
| EPWPRS | Municipal Performer (https://municipalperformer.com) |
| EPWPRSDPW |Production server on EPWP (http://epwprs.dpw.gov.za)|
| TBI | Supporting Global Leaders |
| DEV | Kwantu testing server (htps://kwantu.support)|
| DRDLRPROD | DRDLR production server |
| DRDLRTRAIN | DRDLR training server |

