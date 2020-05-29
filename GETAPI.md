# 1. POST /api/profiles

```
{
    "applicationId":"66862981-9164-4319-c1c2-4bbd7380f919",
  	"communityId":"3af49348-f52f-487c-9666-78a65bd16a96",
  	"limit":"50",
  	"offset":"0",
    "include_data":"false",
  	"filter":"111"
  
}
```

Default sorting based on title internally\
Default limit 25\
Default Offset 0\
Optional: include_data: true/false : by default false\
Optional: limit (number)\
Optional: offset (number)\

Response:

```
{
    "isError":false,
    "message": "",
    "response":{
        "total_rows": 573,
        "etag": "15bde160810a9e",
        "limit": 25,
        "offset": 0,
        "rows: [
             {
                "id": "3df9c4fe-41d3-4ba2-a4dd-a970207dbef8",
                "sdo": "ChristianAidPartnerDetails-f3275c5b-59dc-4cfb-b16a-11938712b768",
                "title": "BMF",
                "model": {
                    "ChristianAidPartnerDetails": {
                        "describeYourself": {
                            "code": "",
                            "label": ""
                        },
                        "PartnerFullName": "Benchmarks Foundation",
                        "Country": {
                            "code": "",
                            "label": ""
                        },
                        "partnerUUID": "9B5806FD-5F1F-E111-8768-005056BE001C",
                        "PartnerName": "BMF"
                    }
                }
            }
            ......
             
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
