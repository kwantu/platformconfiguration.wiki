[back](https://github.com/kwantu/platformconfiguration/wiki)

# Elastic Heat Map

## Configuration

![image](https://user-images.githubusercontent.com/89082670/216955204-9f54dfaf-6463-4a07-8a01-b0eae4c44e2a.png)

| Property| Description |
| ------- | ----------- |
| Field | This is the field that will determine the "score" field for the heat map. This will be aggregated using the function selected |
| Group By | This field is crucial for the aggregation and, at the moment, for all cases _YOU MUST_ include the boundary label and code |
| Function | Defines the aggregation applied to the field such as: count, sum etc. |
| Boundary field | This is crucial and defines the code to use for the boundary |
| Boundary label | This defines the label displayed on the map for each boundary |


# Map (SDO)

![image](https://user-images.githubusercontent.com/89082670/216957475-ef3ca359-6b4b-48ec-9603-546ceef85c41.png)

| Property| Description |
| ------- | ----------- |
| Field | This is the field that will determine the geo locations for the map markers. You must select the "geodata" from a map object. For example: `MyMap-geodata`|
