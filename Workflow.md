# Introduction

The Kwantu platform includes a fully configurable workflow engine.  This defines the business logic for your app.

Workflow may include one or more processes, each of which may have multiple steps.  Each step can be assigned to a user or user role (for example where the user must enter data in a form) or to one or more actions (for example to check for duplicates or call and API).  Each step may have one or more transitions which define the steps that follow.

# Context

Workflow is part of an app and is defined in a workflow configuration file for the app.  All communities adopting and using an app will use the same workflow.  By editing this configuration file you can define the workflow followed in the app.

# Workflow configuration file

Please see [this article](https://github.com/kwantu/platformconfiguration/wiki/Workflow-configuration-file) for an overview of the workflow configuration file.

# How to articles

Please refer to the following how to guides for guidance.

* How to set the title for a sub process instance