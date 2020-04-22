[back](https://github.com/kwantu/platformconfiguration/wiki/Adoption-level-functions)

# Public forms
To configure public access to a form any community can now publish a public link where we can configure to create a new instance or new subprofile for the new joinee.  Configuration section is placed in the community config and it looks like...

(As planned, a config workflow needs to generate this section via worker execution)

## To create new subprofile inside application adoption scope
```json
"tokenAccess": {
    "TOKEN101": {
      "application": {           //SCOPE   application/profile/subprofile, examples below
        "applicationId": "AAAAAA",
        "create": {
          "category": {         //ACTION    category/newinstance, examples below
            "id": "XXXXXX"
          }
        }
      }
    }
  }
```

## To create new subprofile inside profile scope
```json
"tokenAccess": {
    "TOKEN101": {
      "profile": {
        "profileId": "BBBBBBBBB",
        "create": {
          "category": {
            "id": "XXXXXX"
          }
        }
      }
    }
  }
```

## To create NEW INSTANCE process inside application scope
```json
"tokenAccess": {
    "TOKEN101": {
      "application": {
        "applicationId": "AAAAAA",
        "create": {
          "newinstance": {
            "processId": "YYYYYYYYY"
          }
        }
      }
    }
  }
```

## To create NEW INSTANCE process inside profile scope
```json
"tokenAccess": {
    "TOKEN101": {
      "profile": {
        "profileId": "AAAAAA",
        "create": {
          "newinstance": {
            "processId": "YYYYYYYYY"
          }
        }
      }
    }
  }
```

## To create NEW INSTANCE process inside subprofile scope
```json
"tokenAccess": {
    "TOKEN101": {
      "subprofile": {
        "profileId": "AAAAAA",
         "subprofileId": "AAAAAA",
        "create": {
          "newinstance": {
            "processId": "YYYYYYYYY"
          }
        }
      }
    }
  }
```