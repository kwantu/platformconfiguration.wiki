# Introduction

When a sub process instance is instantiated it must be given a title.  There are two options for how this title is set:

* The user is prompted to enter a title when the workflow is started
* The workflow can set a default title, which can then be updated

In cases where a default title is set, the workflow may then update that title based on a value entered in a data object.  This enables the workflow title to be set based on a value (or values) entered in a data object.

## Prompting the user to enter a title for the workflow

Each workflow process has an instanceTitle block where the behaviour for instantiation is defined.  Please see the example below:

```javascript
"instanceTitle": {
    "message": {
        "i18n": {
            "pt": "Digite o nome do perfil do distrito",
            "en": "Please enter the name for the district profile",
            "_id": "uuid"
        }
    },
    "_label": "Title",
    "_show": false
},
```

This example has the following parameters.

| Parameter        | Explanation           | Possible values  |
| ------------- |:-------------:| -----:|
| message      | A message shown to the user prompting them to enter a name for the workflow.  This may be entered in one or more languages. | "en": "Prompt text for user goes here" |
| _show     | Determines if the prompt to enter a title is shown or not.      | true or false |

## Configuring how the title is updated

You may also use workflow to update the title based on a variable in a data object in the workflow.  This enables you to update a default title with a more meaningful one once the user has completed the workflow.

```javascript	
{
    "_id": "spTitle",
    "_seq": 2,
    "description": {
        "i18n": {
            "_id": "",
            "en": "test"
        }
    },
    "method": {
        "subProcessInstance": {
            "setTitle": {
                "calculated": {
                    "elements": [
                        {
                            "elementProperty": {
                                "elementId": "Farms",
                                "indicatorSetId": "drldrlandacquisitionform"
                            }
                        },
                        {
                            "constantValue": {
                                "value": "ID"
                            }
                        },
                        {
                            "elementWrapper": {
                                "elementId": "category.term",
                                "indicatorSetId": "drldrlandacquisitionform"
                            }
                        },
                        {
                            "currentDate": {
                                "today": ""
                            }
                        },
                        {
                            "randomDigits": {
                                "digits": 5
                            }
                        },
                        {
                            "profileObjectElement": {
                                "elementId": "Name",
                                "indicatorSetId": "appProfile"
                            }
                        },
                        {
                            "profileObjectWrapper": {
                                "indicatorSetId": "appProfile",
                                "wrapperElementId": "source"
                            }
                        }
                    ],
                    "separator": "-"
                }
            }
        }
    }
}
```

The example above shows a range of parameters you may use.  These include:

| Parameter        | Explanation           | Possible values  |
| ------------- |:-------------:| -----:|
| elementProperty      | Any value of a data object within that subprocess | |
| constantValue | Any constant/fixed value      |  |
| elementWrapper | Any value that needs to be fetched from the data object wrapper |  |
| currentDate | Current date |  |
| randomDigits | Any random digit. You can configure the length of the digits used |  |
| randomDigits | Any random digit. You can configure the length of the digits used |  |


 -  -  - .
profileObjectElement - Any element value from the profile indicator for example use profile name in any other subprocess title
profileObjectWrapper - Any wrapper value from profile indicator
The separator element at the end is used to specify how multiple parameters will be separated.

Make sure to add this action after the authorise action as these actions will operate on the approved element fields, which will not be populated until the data object is approved.

You may also add this action to any of the post actions in any of the user assigned steps in the workflow.
