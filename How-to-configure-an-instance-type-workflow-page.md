Apps that have new instance type workflows have a page that shows a list of all of these instances.  By default you can access this page from the relevant workflow.  You may also display this as a page in the profile navigation.

Following is an example of the code.  This is added within the profileSettings area of the [application configuration file](https://github.com/kwantu/platformconfiguration/wiki/Application-configuration-file).

```
"listWorkflows": [
            {
                "label": "Assessments",
                "processId": "KnowledgeModuleUnitWF",
                "subprocessId": "spKnowledgeModuleUnitWF",
                "type": "subprofile",
                "category": "Modules"
            }
        ],
```
The following parameters can be adjusted.
