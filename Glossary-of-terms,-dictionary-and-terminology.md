Created by Rob Worthington on Nov 12, 2016. Copied from the Kwantu [wiki](http://w.kwantu.net/display/CON/Terminonology) to Github 2018-12-10

| Term              | Explanation | Place in UI view model | Place in Config file |Link|
|-------------------|-------------|------------------------|----------------------|----|
|accordion          | An accordion is a collapsible panel containing a form and is part of a `panelSet`.| | |[link](https://github.com/kwantu/platformconfiguration/wiki/How-to-configure-a-form-without-an-accordion) |
|Action| An automated action performed by the workflow. May include API calls to external systems as well as internal actions.| | |[Link](https://github.com/kwantu/platformconfiguration/wiki/Workflow-actions) |
|adoption profile   |Is the core data inherited by an app when it is adopted within a community | | |[link](https://github.com/kwantu/platformconfiguration/wiki/How-to-update-the-adoption-profile-title) |
|app                |An app is a higher-level profile that contains **core data** and a set of lower-level profiles and every profile contains a (set or collection) of indicator sets, data objects, workflows, taxonomies and reports, that relate to one specific business process.| | |[Link](https://github.com/kwantu/platformconfiguration/wiki/App) |
|breadcrumbs        | | | | [link](https://github.com/kwantu/platformconfiguration/wiki/How-to-update-the-adoption-profile-title)|
|button             | A button is a user interface Widget, like: `radio` or a event trigger `button`. | | |[link](https://github.com/kwantu/platformconfiguration/wiki/How-to-automatically-start-the-workflow-when-the-user-clicks-the-profile-creation-button) |
|channel            | The application channel, which is used to tag any other config files associated with an app. It is used to determine which files are synchronised to which app | | |[link](https://github.com/kwantu/platformconfiguration/wiki/Workflow-configuration-file) |
|core data          | Data that is part of the app configuration by default as opposed to custom data, created by the Kwantu platform developer during configuration, that is part of (subordinate or lower-level) profiles of an app. The _"**data object** envelope"_ includes a set of core fields that are always available. This ensures interoperability between data objects. | | |[link](https://github.com/kwantu/platformconfiguration/wiki/Standard-data-envelope) |
|community| A password protected web site. Can adopt one or more apps and create accounts and roles for users| | |[link](https://github.com/kwantu/platformconfiguration/wiki/Community) |
|component| A functional module in the platform.  Examples include the workflow component, taxonomy component, search component and reports component| | |[toLink]() |
|configuration      | An arrangement of elements in a particular form, figure, or combination. | | |[link](https://github.com/kwantu/platformconfiguration/wiki/Configuration-checklist) |
|configuration file | This is a file of hierarchical data and meta data in the form of XML or JSON | | |[link](https://github.com/kwantu/platformconfiguration/wiki/Transforming-data-object-configuration-files) |
|data object        | A Data Object, abbreviated to (DO or SDO) in this wiki, is the mechanism by which the platform knows about data. It is the data about the data. It is the meta data. It is a prerequisite for views workflows, searches and reports... all of which comprise an app. | | |[link](https://github.com/kwantu/platformconfiguration/wiki/Data-Objects)|
|data object envelope|The "data object envelope" includes a set of core fields that are always available. This ensures interoperability between data objects.| | |[link](https://github.com/kwantu/platformconfiguration/wiki/Standard-data-envelope) |
|Data Registry| A list of apps created by different organisations that may be shared with specific communities. Communities using a shared app may also share data collected using that app back to the Data Registry to aggregate across communities | | |[link](https://github.com/kwantu/platformconfiguration/wiki#data-registry) |
|display objects    | Can be grouped into panelSet along with components.| | | [link](https://github.com/kwantu/platformconfiguration/wiki/How-to-specify-the-order-of-data-objects-and-which-are-displayed-in-each-step) <br> [link](https://github.com/kwantu/platformconfiguration/wiki/Data-object-PanelSet-tag)|
|element            | Elements are the building blocks of views, but they originate in the DO | | |[link](https://github.com/kwantu/platformconfiguration/wiki/Data-object-elements) |
|Element| A type of fields in an indicator set (for example a date picker, bio-metric identification element or drop down menu)| | |[link](https://github.com/kwantu/platformconfiguration/wiki/Data-object-elements) |
|field              | Fields originate in the DO. A DO mostly has multiple views (at least an "edit" and a "readonly" view) on it and the number is unlimited. Elements in the view model can contain one field each. In the case of the `elRepeat` which defines a table, each cell in the table is a field within the element| | | [link](https://github.com/kwantu/platformconfiguration/wiki/Fields-in-Data-Objects) |
|form               | When an Element has multiple fields in it, it  is often referred to as a form from the user interface perspective, because the element's fields are rendered in a collapsible panel called an accordion| | |[toLink]() |
|functional module| Is a component in the platform.  Examples include the workflow component, taxonomy component, search component and reports component| | |[toLink]() |
|Indicator Set Category| This is a type of data collection form. For example a meeting form, a participant form or a project form| | |[toLink]() |
|Indicator Set Instance| This is an instance of a category of an indicator set. For example, a meeting form may be completed multiple times by different people. Each person will create a new instance. If the same instance is edited it will create a new sequence.| | |[toLink]() |
|Indicator set| A data collection form that can be used across multiple apps| | |[toLink]() |
|Notifications      |Notifications alert users to information or a request so that they can act on it.| | |[Link](https://github.com/kwantu/platformconfiguration/wiki/Notifications) |
|pages              | Apps are created with a core set of pages. These may be hidden from users with page level permissions. There are also optional pages that may be added to your app. | | | [link](https://github.com/kwantu/platformconfiguration/wiki/App#pages)|
|panel              | The `panelSet` is a more advanced layout concept that allows for the grouping of components and display objects into a single visual UI feature. It can be configured in accordions, tabs or wizard structure | | |[link](https://github.com/kwantu/platformconfiguration/wiki/Data-object-PanelSet-tag) |
|permissions        | Apps and communities each have permissions associated with them | | |[app](https://github.com/kwantu/platformconfiguration/wiki/App-permissions) [community](https://github.com/kwantu/platformconfiguration/wiki/Community-permissions) |
|process            | Key concepts for a workflow are: (Process; sub processes; and steps). A process is instantiated by a user in a workflow at run-time. Each workflow process must be defined as either a `newSequence` or a `newInstance`| | | [link](https://github.com/kwantu/platformconfiguration/wiki/Workflow)|
|Process| Workflow may contain one or more processes. Each process deals with a specific set of steps. Processes may be interdependent.| | |[toLink]() |
|Profile| An instance of an app. Depending on the process that the app models, this may be a project, a site or a facility.| | |[toLink]() |
|radio              | | | |[toLink]() |
|report             | | | |[toLink]() |
|search| Is kind of view on a Data Object which is used by a user interface pick-list  | | |[Link](https://github.com/kwantu/platformconfiguration/wiki/Kwantu-Entity-list#search) |
|Sequence| Each indicator set, taxonomy and workflow sub process instance creates a new sequence each time it is edited. This keeps a record of who edited what and when| | |[toLink]() |
|Step| Each sub process instance may have one or more steps. These can contain user tasks or systems actions| | |[toLink]() |
|Sub Process Instance| Each process may have one or more sub process instance. Each instance is assigned to a specific user and tracks their version of the process.| | |[toLink]() |
|sub-process        | | | |[toLink]() |
|tabs               | A tab is part of a `panelSet`.| | | [link](https://github.com/kwantu/platformconfiguration/wiki/Data-object-PanelSet-tag)|
|Task| A task assigned to a user in a workflow step. For example to complete a form or approve data entered on a form|  | |[toLink]() |
|Taxonomy| A set of keywords used to code or cross reference data on an indicator set | | |[Link](https://github.com/kwantu/platformconfiguration/wiki/Search-taxonomy) |
|user               |A User is a person who has a valid user-name and pawword on the Kwantu platform and has been assigned at least one role and is part of a community and has access to at least one app | | |[link](https://github.com/kwantu/platformconfiguration/wiki/User-management) |
|version            | All apps are versioned. This starts with version 1 and increments to 2 and on as you release a new version. All the configuration files associated with the app may also be versioned. | | | [link](https://github.com/kwantu/platformconfiguration/wiki/App#versions) |
|widget             | | | |[toLink]() |
|wizard             | A Wizard is part of a `panelSet`. | | | [link](https://github.com/kwantu/platformconfiguration/wiki/Data-object-PanelSet-tag)|
|Workflow| One or more processes, sub-processes and steps that manage a set of tasks and actions required to complete a business function.| | |[toLink]() |
