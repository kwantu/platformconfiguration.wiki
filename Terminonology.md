Created by Rob Worthington on Nov 12, 2016. Copied from the Kwantu [wiki](http://w.kwantu.net/display/CON/Terminonology) to Github 2018-12-10

|Term|Explanation|
|----|-----------|
|Community| A password protected site. Can adopt one or more apps and create accounts and roles for users|
|App| A collection of indicator sets, workflows, taxonomies and reports that relate to one specific business process|
|Indicator set| A data collection form that can be used across multiple apps|
|Workflow| One or more processes and sub-processes that manage a set of tasks and actions.|
|Element| A type of fields in an indicator set (for example a date picker, bio-metric identification element or drop down menu)|
|Component| A functional module in the platform.  Examples include the workflow component, taxonomy component, search component and reports component|
|Data Registry| A list of apps created by different organisations that may be shared with specific communities. Communities using a shared app may also share data collected using that app back to the Data Registry to aggregate across communities|
|Profile| An instance of an app. Depending on the process that the app models, this may be a project, a site or a facility.|
|Process| Workflow may contain one or more processes. Each process deals with a specific set of steps. Processes may be interdependent.|
|Sub Process Instance| Each process may have one or more sub process instance. Each instance is assigned to a specific user and tracks their version of the process.
|Indicator Set Category| This is a type of data collection form. For example a meeting form, a participant form or a project form|
|Indicator Set Instance| This is an instance of a category of an indicator set. For example, a meeting form may be completed multiple times by different people. Each person will create a new instance. If the same instance is edited it will create a new sequence.|
|Step| Each sub process instance may have one or more steps. These can contain user tasks or systems actions|
|Task| A task assigned to a user in a workflow step. For example to complete a form or approve data entered on a form
|Action| An automated action performed by the workflow. May include API calls to external systems as well as internal actions.|
|Taxonomy| A set of keywords used to code or cross reference data on an indicator set|
|Sequence| Each indicator set, taxonomy and workflow sub process instance creates a new sequence each time it is edited. This keeps a record of who edited what, when|