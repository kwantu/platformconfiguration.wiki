Welcome to our configuration documentation for the Kwantu platform.

## Business process Analyst guide

Before an app can be developed, business process analysis is required in order to understand and document a specification for an app.  Refer to the [Analyst guide here](https://github.com/kwantu/platformconfiguration/wiki/Kwantu-Analyst-guide).

## App development Guide

The app development process has a recommended sequence of steps. Refer to the app [Developer guide here](https://github.com/kwantu/platformconfiguration/wiki/Kwantu-platform-application-development-process-User-Guide) where these steps are summarised and detailed.

## Guide to operations

The operation of the Kwantu platform and its environment has is not much different from the challenges faced by IT operations in most organisations. Whether it's an in-sourcing, outsourcing, cloud or blend, the problems are the same and the solutions need to solve them. This guide talks to the issues of managing (backup & recovery, high availability computing, scale, migrations and integration, [stack, platform & app upgrades]) on the Kwantu platform and the features techniques and tips which will benefit operations staff responsible day-to-day business continuity.

# Reference documentation

## General architecture and concepts

* [What is the Kwantu platform?](https://github.com/kwantu/platformconfiguration/wiki/What-is-the-Kwantu-platform%3F)
* [Key concepts and terms](https://github.com/kwantu/platformconfiguration/wiki/Entity-list)
* [Entity list](https://github.com/kwantu/platformconfiguration/wiki/Entity-list)
* [Entity relationship diagram](https://drive.google.com/open?id=1th0L7YWti1COsTS9X8AL2J0sdpOXr6DS) --> [Edit in draw.io](https://www.draw.io/#Wfcdd6e41e2558ad4%2FFCDD6E41E2558AD4!104)
* [Entity relationships](https://github.com/kwantu/platformconfiguration/wiki/Entity-relationships)
* [Application programming interface](https://github.com/kwantu/platformconfiguration/wiki/API)

## Public portal
The public portal uses STRAPI and nextjs to render a portal website with extracted data for use either publically or internally.
* [Strapi configuration](https://github.com/kwantu/platformconfiguration/wiki/Strapi)

## Communities

* [Community](https://github.com/kwantu/platformconfiguration/wiki/Community)
* [Adoption level functions](https://github.com/kwantu/platformconfiguration/wiki/Adoption-level-functions)

## Apps

This section of the documentation covers Apps. 
1. [Apps](https://github.com/kwantu/platformconfiguration/wiki/App).  
2. Apps are containers with includes their own [pages](https://github.com/kwantu/platformconfiguration/wiki/App-pages), 
3. App [roles](https://github.com/kwantu/platformconfiguration/wiki/Roles), 
4. App [permissions](https://github.com/kwantu/platformconfiguration/wiki/App-permissions) and 
5. App [workflow](https://github.com/kwantu/platformconfiguration/wiki/Workflow).  
6. They reference shared [data objects](https://github.com/kwantu/platformconfiguration/wiki/Data-Objects) and 
7. [taxonomies](https://github.com/kwantu/platformconfiguration/wiki/Taxonomies).  
8. Apps may be configured in multiple [languages].
9. Some workflow actions may only be processed on the server. [Here is a reference of those actions](https://github.com/kwantu/platformconfiguration/wiki/Workflow-Configuration-of-Server-side-actions)
10. There is a GIS tool included that allows for the display and edit of [map data.](https://github.com/kwantu/platformconfiguration/wiki/GIS-configuration)
11. The special [Performance Application widgets may be found here](https://github.com/kwantu/platformconfiguration/wiki/Performance-APP)
12. Creating and configuring [help files for an app.](https://github.com/kwantu/platformconfiguration/wiki/App-configuration-Help-Files)

Get started [here](https://github.com/kwantu/platformconfiguration/wiki/App).

## Reports and Dashboards

1. [Reports](https://github.com/kwantu/platformconfiguration/wiki/Reports)
2. [Dashboards](https://github.com/kwantu/platformconfiguration/wiki/Dashboards)

## API to access the workflow directly

* [GET API to retrieve data from the system](https://github.com/kwantu/platformconfiguration/wiki/GETAPI)
* [API to update the system using the workflow engine](https://github.com/kwantu/platformconfiguration/wiki/POSTAPI)
* [External API: Accessing data objects through the API as a feed](https://github.com/kwantu/platformconfiguration/wiki/Accessing-data-objects-through-the-external-API)

## Data registry

* Interoperability
* Shared apps
* Shared resources
* Shared data

## Support and maintenance services and procedures<br>
* This section deals with all those [support and maintenance services and procedures](https://github.com/kwantu/platformconfiguration/wiki/Support-and-Maintenance-Services-and-Procedures) used to perform updates on the databases and data, set up communities etc.
* [Manage indexes](https://github.com/kwantu/platformconfiguration/wiki/Managing-indexes) 
* [Configuration builds to production](https://github.com/kwantu/platformconfiguration/wiki/Service-to-publish-configuration-for-a-community-to-the-production-server)
* [Setting up online help](https://github.com/kwantu/platformconfiguration/wiki/Setting-up-online-help)
* [Daily System Administration](https://github.com/kwantu/platformconfiguration/wiki/Daily-Systems-Administratrion)
* [Daily System Administration for DRDLR](https://github.com/kwantu/platformconfiguration/wiki/Daily-Systems-Administratrion-DRDLR)
* [Support for individual apps](https://github.com/kwantu/platformconfiguration/wiki/Support-for-Apps)
* [Restart servers](https://github.com/kwantu/platformconfiguration/wiki/Restart-servers)
* [Couchdb database maintenance](https://github.com/kwantu/platformconfiguration/wiki/Couchdb-database-maintenance)
* [Strapi and mongodb administration](https://github.com/kwantu/platformconfiguration/wiki/Strapi-mongo-administration)

## Installation and upgrade

* [Server requirements](https://github.com/kwantu/platformconfiguration/wiki/Server-requirements)
* [Installation](https://github.com/kwantu/platformconfiguration/wiki/Installation)
* [Builds](https://github.com/kwantu/platformconfiguration/wiki/builds)
* Developer environment
* [Configuration environment](https://github.com/kwantu/platformconfiguration/wiki/Configuration-environment)
* [Securing existdb](https://github.com/kwantu/platformconfiguration/wiki/Securing-existdb)


## Load and performance testing

* [Configure performance and load testing services](https://github.com/kwantu/platformconfiguration/wiki/load-testing)

## Lucene and Clouseau

* [Clouseau index issues](https://github.com/kwantu/platformconfiguration/wiki/lucene-clouseau-issues)

## ETL, Reports and Dashboards

* [Managing the ETL environment](https://github.com/kwantu/platformconfiguration/wiki/etl-environment-mysql)
* [Setting up the ETL to ElasticSearch](https://github.com/kwantu/platformconfiguration/wiki/etl-to-elasticSearch)
* [Setting up the ETL for Couchdb to Oracle transformatiom](https://github.com/kwantu/platformconfiguration/wiki/Setting-up-ETL-for-couchdb-to-Oracle)
* [Setting up the ETL for Couchdb to MySQL transformatiom](https://github.com/kwantu/platformconfiguration/wiki/etl-for-couchdb-to-MySQL)
* [Configure graphs with Vega lite](https://github.com/kwantu/platformconfiguration/wiki/Reporting-graphs-vegaLite)

## Tools and utilities

* [Various tools to assist with maintenance and support functions](https://github.com/kwantu/platformconfiguration/wiki/Platform-support-and-maintenance-tools)
* [Configuring backups](https://github.com/kwantu/platformconfiguration/wiki/Platform-configuring-backups)

## GIS and OpenMapTiles data

* [Configure maps using leaflet and dashboards](https://github.com/kwantu/platformconfiguration/wiki/configuration-maps-leaflet-dashboards)
* [Build a map vector tiles with open street map](https://github.com/kwantu/platformconfiguration/wiki/GIS-OpenStreetMap)
* [Convert map boundaries for a country](https://github.com/kwantu/platformconfiguration/wiki/GIS-Convert-map-boundaries-for-a-country)

# Other client specific applications
1. [EPWP](https://github.com/kwantu/platformconfiguration/wiki/EPWP_Setup)
2. [SEF](https://github.com/kwantu/platformconfiguration/wiki/SEF_Support_processes)

# Configuration apps

This covers the specification for apps to configure apps on the platform.

| App        | Description           |  Link |
| :------------- |:-------------| :-----|
| Config apps | Covers the community, app and workflow config apps | https://docs.google.com/document/d/1LuEnuP9WzAT4fyMUc4P5U85YXmC0_eF4UxfTIszOXcs/edit# |
| Taxonomy | Covers the taxonomy editor | https://docs.google.com/document/d/1Z3ZjA4HZ--Rc3sRfqk1RSThpI3gKulvKroFcXbB9U0k/edit#heading=h.3ofsqig2719p |
| Reports | Covers the reports | https://docs.google.com/document/d/16Io6k4uz2JD0sJlrP-9O8nxl1r2af1Zm0uc83he8aV4/edit# |

# Platform specification

This covers the specification for core platform functionality.

| Module        | Description           |  Link |
| :------------- |:-------------| :-----|
| User management | Covers user management | https://docs.google.com/document/d/1tLvlcWyxyEyA_02gFR3dQvK8Y8EAgLolu-BI6adus8Y/edit# |
| Notifications | Covers platform notifications | https://docs.google.com/document/d/1djrVPUX8-r8dvRE9-VRnFqRK0SHAVLi98nPJ2Y931Sg/edit# |
| |  |  |
