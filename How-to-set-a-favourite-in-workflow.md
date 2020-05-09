[back](https://github.com/kwantu/platformconfiguration/wiki/Workflow)
# Workflow action to set a favourite

There is a workflow action to set a favourite to a user

```json
{
  "_seq": 1,
  "method": {
    "generalFunctions": {
      "addToFavourites": {
        "context": <profile/subprofile/subprocess>,
        "user": {
          "indicator": {
            "indicatorSetId": "desteaBusinessDetails",
            "elementId": "userId"
          }
        }
      }
    }
  },
  "_id": "profileFav",
  "description": {
    "i18n": {
      "en": "test",
      "_id": ""
    }
  }
}
```
## User to assign favourites to:
1. Read the user value from an element in the data model
```json
"user": {
          "indicator": {
            "indicatorSetId": "desteaBusinessDetails",
            "elementId": "userId"
          }
}
```
2. Select the user assigned to a specific step
```json
"user": {
          "stepAssignedFromStep": {
          "stepId": "xxxStepId"
        }
}
```