# Simple Bar Chart

Layout 

![image](https://user-images.githubusercontent.com/13048828/200741581-d20a675e-a4b9-4dc1-9b25-c0027e9ce23f.png)

Note: Simple bar needs a xaxis and a value for all the records. To prepare this in datasource define field in field list (only one field) and a groupBy normally by document Id so that all docs comes in response. We also have to define the xAxis property. add this xAxis to groupBy to bring in response. also use any aggr function as we are using groupBy mostly we use sum or average. This will not make any difference as we are using groupBy document id

Config

```
"elasticChart": {
            "sdoSetId": "performanceQuarterlyDashboard:1",
            "uiView": "",
            "canEdit": "",
            "field": "percentTargetsMet",
            "chartType": "bar",
            "Label": "percentTargetsMet",
            "GroupBy": "_id",
            "Xaxis": "nodeName",
            "Yaxis": "",
            "Y1axis": "",
            "template": "{\"xAxis\":{\"type\":\"category\",\"data\":[]},\"yAxis\":{},\"series\":{\"data\":[],\"type\":\"bar\",\"showBackground\":true,\"backgroundStyle\":{\"color\":\"rgba(180, 180, 180, 0.2)\"}}}",
            "chart": "",
            "workflowStatus": "",
            "functionField": "sum",
            "acrossCommunity": false,
            "XaxisGrouping": false,
            "seriesField": "",
            "contextFilter": "",
            "GroupBy2": "nodeName",
            "GroupBy3": "",
            "GroupBy4": "",
            "GroupBy5": "",
            "filterMapping": []
          }
```

Rendered chart

![image](https://user-images.githubusercontent.com/13048828/200745844-8bf404e5-0547-45de-a7c7-f89e2d56408e.png)



