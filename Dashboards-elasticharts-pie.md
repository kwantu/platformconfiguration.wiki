# Pie Chart

### Layout

![image](https://user-images.githubusercontent.com/13048828/200509027-a396534f-d45e-4b6c-a475-4b4627a703e8.png)

### Config

![image](https://user-images.githubusercontent.com/13048828/200501968-a5916667-5ada-4267-8813-fb7de86eaf18.png)

For pie chart the following config is needed:

Widget - Select Elastic KPI
SDO - Select the SDO on which the KPI will operate
Field - Enter the element ID for the field on which the KPI will operate.

- Use meta._id for document ID
- Enter two fields with comma separation for a percentage

Function - Select count, count distinct or sum
Prefix and Suffix - text entered here will appear before or after the KPI value
JS function - select if you wish to calculate a percentage.  See note above on the Field
Filters - Select the matching fields that relate to the filters
Run across communities - used in hub communities.  Will aggregate the KPI across all nodes
Decimal - select how many decimal places are shown

——

Pie chart

Group by taxonomy code
Count
Field = same as taxonomy

### Rendered Pie chart

![image](https://user-images.githubusercontent.com/13048828/200509373-7d02e2a0-315e-4612-aed4-2f5d9a1b2942.png)

### Datasource call

`https://staging.kwantu.net/exist/rest/db/kwantu-resource/api/rest/datasource.xq?communityId=7c8fc6e6-9ac1-47e2-b94b-4ef91bf837ce&setId=performanceQuarterlyDashboard&field=targetsAchievedCount,targetsNotAchieved&type=elasticChart&function=sum&acrossCommunity=`
### Response
```
{
    "q": {
        "size": 0,
        "aggs": {
            "targetsNotAchieved2": {
                "sum": {
                    "field": "targetsNotAchieved"
                }
            },
            "targetsAchievedCount1": {
                "sum": {
                    "field": "targetsAchievedCount"
                }
            }
        }
    },
    "result": [
        {
            "targetsNotAchieved": 4,
            "targetsAchievedCount": 4
        }
    ]
}
```

There will be 2 fields extracted from the response, in this case, targetsNotAchieved and targetsAchievedCount which are rendered in the pie.