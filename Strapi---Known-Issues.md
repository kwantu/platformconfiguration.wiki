## [Return to Home Page](https://github.com/kwantu/platformconfiguration/wiki/Strapi)

# Known Issues for Strapi.

| Area | Description | Stage | Ticket |
| ---- | ----------- | ------ | ----- |
| Elastic Widgets | There is currently no way to pre-filter for specific widgets. The reasoning behind this is we may want to have a chart be pre-filtered but not filter the other widgets on the dashboard | Discussion | N/A |
| Elastic Pie Chart | Can we provide labels that are not dynamically set by fields in elastic? | Discussion | N/A |
| Elastic Pie Chart | Can we provide percentages upon mouse-over of a segment in the chart? | Discussion | N/A |
| Elastic Bar Chart | What is the purpose of the X axis, Y axis, Field, Label | Discussion | N/A |
| Elastic Bar Chart | Can we create stacked and grouped bar charts? | Discussion | N/A |
| Elastic Mix-line-bar Charts | What is the purpose of the X axis, Y axis, Y1 axis, Field, Label | Discussion |N/A |
| Elastic Kpi | Is it possible to have where clauses for kpis so that, For example: A user may want a count of the field `gender` where that value is equal to `Male` | Discussion |N/A |
| Elastic Kpi | Check functionality of the JS Function. Current understanding is this only works if in the `field` section you enter `numerator,denominator` and then the function will calculate the percentage difference as `numerator / denominator * 100`. If you use the aggregation functions `sum`, `average`, etc... do these apply to the `numerator` and `denominator` before the percentage function is then applied? | Discussion |N/A |