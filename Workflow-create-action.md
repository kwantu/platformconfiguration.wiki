This action instantiates the data objects in the workflow sub process instance. If you have more than one data object in subprocess then all are instantiated.

Following is an example of the code for this action:

```
{
    "_id": "form.create",
    "_seq": 1,
    "description": {
        "i18n": {
            "_id": "uuid",
            "en": "Description of action"
        }
    },
    "method": {
        "form": {
            "create": "indicatorConfig"
        }
    },
    "setDraft": true,
    "setWorkflowLabelInField": "appProfile.Name",
    "setWorkflowLabelInTitle": true
}
```
This includes the following parameters.

| Parameter        | Explanation           | Options  |
| ------------- |:-------------:| -----:|
| method | The main option used is indicatorConfig . The other options are only used in the performance app. | indicatorConfig, performanceKey, performancePeriod or auditKey |
| setDraft | New instances of a data object are set to a draft status. | true or false |
| setWorkflowLabelInField | Takes the title given for the workflow sub process instance and uses it to set a value in a field | Data object set ID and element ID |
| setWorkflowLabelInTitle | Takes the title given for the workflow sub process instance and uses it to set the title of a data object instance | true or false |

