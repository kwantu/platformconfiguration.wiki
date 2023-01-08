[back]()
# Managing Indexes
## Creating indexes
https://github.com/kwantu/platformconfiguration/wiki/Service-to-create-indexes-for-a-community-in-couchdb

## Clouseau search indexes
The following clouseau search indexes are used

1. "bucket": "kwantu_apps_<COMMUNITY_ID>"

| Index|Notes|
| :------| :---|
| _design/clouseau/_search/list| |
| _design/clouseau/_search/userRole| |
| _design/clouseau/_search/assignee| |
| _design/clouseau/_search/activityRoleUser| |
| _design/clouseau/_search/title| |
| _design/clouseau/_search/searchWorker| |
| _design/clouseau/_search/sdo| |
               
"bucket": "kwantu_configs"          

_design/clouseau/_search/qrcode

"bucket": "kwantu_user_notifications_<USER_ID>"

_design/clouseau/_search/notifications
_design/clouseau/_search/fav

