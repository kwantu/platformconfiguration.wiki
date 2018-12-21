Created by Rob Worthington, last modified on Sep 17, 2018 copied from Kwantu Wiki on 2018-12-10.

The application config file defines the following parameters for each application

| Parameter | Significance | Example |
| --------- | ------------ | ------- |
| `_id` | The application ID |
| `channels` | The application channel, which is used to tag any other config files associated with this app |
| `childApps` | Other apps which will be linked to this one. The parent app links to the child app |
| `indicators` | The data objects which will be referenced in the app  |
| `languages` | Languages in which the app is available |
| `name` | The app name | 
| `permissions` | Permissions for the app |
| `profileSettings` | Definitions for the apex, profile and sub profile, including default names and translations for labels |
| `roles` | The roles used in the app and their levels |
| `taxonomies` | Taxonomies used in the app, their IDs and UUIDs |

The following file shows an example of the app config.
Code example:

`Source to be inserted here please...`

[How to automatically start the workflow when the user clicks the profile creation button](https://github.com/kwantu/platformconfiguration/wiki/How-to-automatically-start-the-workflow-when-the-user-clicks-the-profile-creation-button)

[How to update the adoption profile title](https://github.com/kwantu/platformconfiguration/wiki/How-to-update-the-adoption-profile-title)