# Introduction

When a sub process instance is instantiated it must be given a title.  There are three options for how this title is set:

* The user is prompted to enter a title when the workflow is started
* The workflow can set a default title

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



