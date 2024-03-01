# Preparing location taxonomy and boundary geo files


## Step 1: Preparing taxonomy file

Taxonomies are being stored in kwantu_taxonomies bucket in CouchDB. 

For location taxonomies, we named them as level00 (countries), level 01 (province or similar), level 02 (district or similar) so on...

For the first level of taxonomy structure is
```
{
  "_id": "level00_1", <taxonomy name><underscore><version number>
  "data": {
    "items": {
      "item": [
        {
          "lng": "67.709953" <This is the longitude for the state to represent with a pin location>,
          "lat": "33.93911" This is the latitude for the state to represent with a pin location,
          "code": "AF", <A code (ISO code if possible) for the location>
          "label": {
            "en": "Afghanistan" <Display name of the location>
          }
          
        },
        ....
        ....
        ....
        {
          "lng": "90.356331",
          "code": "BD",
          "label": {
            "en": "Bangladesh"
          },
          "lat": "23.684994"
        }
      ]
     }
  }
}
```

For the second level onwards structure of the file remains same however to establish the mapping we use naming convenstion as 

**<taxonomy_name><underscore><version><underscore><parent_taxonomy_name><underscore><parent_version><underscore><code of parent for which this branch shows children>**

For example: ```level01_1_level00_1_AF```
Here level01 is the name of taxonomy which will list provinces and 1 is the version, followed by level00 as parent taxonomy fillowed by its version, and finally "AF" as the code of Afghanistan, so that **level01_1_level00_1_AF** will list provinces in Afghanistan... similarly ```level01_1_level00_1_ZA``` will list provinces in South Africa and so on...

With the same logic, third level will be named as ```level02_1_level01_1_WC```...

