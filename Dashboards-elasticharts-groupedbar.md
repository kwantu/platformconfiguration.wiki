# Grouped Bar

This is very similar to the stacked bar with the difference that this uses multiple candles to with Xaxis.


Layout

![image](https://user-images.githubusercontent.com/13048828/200645093-b0a5461b-44aa-41ec-b993-8b7e0d1a65e9.png)


Config

```
 "elasticChart": {
            "sdoSetId": "performanceQuarterlyDashboard:1",
            "uiView": "",
            "canEdit": "",
            "field": "percentTargetsMet,percentTargetsNotMet",
            "chartType": "groupedBar",
            "Label": "Percent of targets met,Percent of targets not met",
            "GroupBy": "nodeName",
            "Xaxis": "nodeName",
            "Yaxis": "",
            "Y1axis": "",
            "template": "{\"tooltip\":{\"trigger\":\"axis\",\"axisPointer\":{\"type\":\"shadow\"}},\"xAxis\":{\"type\":\"category\",\"data\":[]},\"yAxis\":{},\"legend\":{},\"series\":{\"data\":[],\"type\":\"bar\",\"barMaxWidth\":40,\"showBackground\":true,\"backgroundStyle\":{\"color\":\"rgba(180, 180, 180, 0.2)\"}}}",
            "chart": "",
            "workflowStatus": "",
            "functionField": "average",
            "acrossCommunity": false,
            "XaxisGrouping": true,
            "seriesField": "",
            "contextFilter": "",
            "GroupBy2": "_subprofileId",
            "GroupBy3": "",
            "GroupBy4": "",
            "GroupBy5": "",
            "filterMapping": []
          }
```

Rendered chart

![image](https://user-images.githubusercontent.com/13048828/200645425-ee5266f1-627d-4322-a399-0ee45a2f5a8e.png)



