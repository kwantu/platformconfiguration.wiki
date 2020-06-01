# Overview
This describes the resources that make up the kwantu data API. All these below endpoints will be used to fetch application data.

# /api/profiles


METHOD: POST
```
{
        "applicationId":"66862981-9164-4319-c1c2-4bbd7380f919",
  	"communityId":"3af49348-f52f-487c-9666-78a65bd16a96",
  	"limit":"100",
  	"offset":"0",
        "include_data":"false",
  	"filter":""
}
```
Required
`
applicationId 
communityId
`

Optional: `limit`: number (default 25)

Optional: `offset`: number (default 0)

Optional: `include_data`: boolean (default false)

Optional: `filter`: string (default none)

Default sorting based on SDO title



Response:

```
{
    "isError": false,
    "message": "",
    "response": {
        "total_rows": 1,
        "etag": "16f80e471b5689",
        "limit": 100,
        "offset": 0,
        "rows": [
            {
                "id": "c9c37b8a-8c81-459f-a97b-136b4559d9ce",
                "sdo": "ChristianAidPartnerDetails-91c11f0a-7f7f-4120-9556-dc7aa6303e7a",
                "title": "KCIU"
            }
        ]
    }
}
```

# 2. /api/processtypes

```
{
    "applicationId":"66862981-9164-4319-c1c2-4bbd7380f919",
  	"communityId":"3af49348-f52f-487c-9666-78a65bd16a96"
}
```

Response

```
{
    "isError": false,
    "message": "",
    "response": {
        "applicationProcesses": [
            {
                "name": "Import data from Promise",
                "processId": "promiseData",
                "subProcessId": "spPromiseImport",
                "type": "Single instance"
            }
            ......
        ],
        "profileProcesses": [
            {
                "name": "Partner details",
                "processId": "profileRegistration",
                "subProcessId": "spProfileRegistration",
                "type": "Single instance"
            }
        ],
        "subprofileProcesses": [
            {
                "name": "Projects",
                "processId": "Projects",
                "subProcessId": "spProject",
                "type": "Multi instance"
            }
            .......
        ]
    }
}
``` 

# 3. /api/subprofiletypes

```
{
    "applicationId":"66862981-9164-4319-c1c2-4bbd7380f919",
  	"communityId":"3af49348-f52f-487c-9666-78a65bd16a96"
}
```

Response

```
{

 	"isError": false,
    "message": "",
    "response": {
    	"rows":[
    		{
    			"type": "localities",
    			"name": "Localities",
    			"sdo": "EPWPLocality"
    		},
    		{
    			"type": "participants",
    			"name": "Participant contracts",
    			"sdo": "EPWPParticipantContracts"
    		}
    	]
    }
}
```
