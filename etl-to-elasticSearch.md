[back to main ...](https://github.com/kwantu/platformconfiguration/wiki)

# ETL Engine

## ETL process and configuration

* [The process is managed by some exist services and MySQL tables. See here for the details.](https://github.com/kwantu/platformconfiguration/wiki/etl-configuration)
* [There is a scheduler based on cron that drives the process.](https://github.com/kwantu/platformconfiguration/wiki/etl-configuration-scheduler)

## Service to track global database changes: etl_type: "all_dbs"

There is a service managed by the etl_type = "all_dbs" that prioritizes the trigger of updates. The process involves the following.
1. The global changes feed is extracted by a service in exist-db.
2. This returns a list of all communities where some change has taken place since the previous feed.
3. For each of these communities it updates the etl Control Table, setting `serverBookmark` and `serverSince` fields for the latest value for that community.
4. The etl Service then prioritizes those communities where changes have taken place, and processes them on a oldest first basis.
5. Once it starts processing a specific community, it processes all the changes for that community to completion before moving on to a next community.
6. See the Scheduler section 

## To create a new etl type 
The

## ETL to Elasticsearch configuration

For each type of process to run, there is an etl_type that manages the process. This maps to the etl service in exist-db that knows how to deal with it.

## The services

### 1. "elasticSpInstance" that processes all work flow instance changes to Elastic search
The process creates the following elasticSearch indexes that tracks each workflow instance:
 

### 2. "elasticWorkerObject" that processes all worker object instances changes to Elastic search
The process creates the following elasticSearch indexes that tracks each workflow instance. 

### 3. "elasticRoles" that processes all the user assignment actions to Elastic search
The process creates the following elasticSearch indexes that tracks each workflow instance. 

