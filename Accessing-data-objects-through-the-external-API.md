[back](https://github.com/kwantu/platformconfiguration/wiki)

# Accessing data objects through the external API

This page describes how to access a feed of data objects through an external API service.

## A generic service to make a feed of data objects from an app and a given community available externally.
The following steps are needed to set this up:
1. Define the api_key in the mysql table `mobile1_8`.`etl_external_api`
2. In this record, specifiy the setIds of all the data objects to be included. They can currently only come from one application and one community per key. They are specified as a comma delimited set with no spaces or breaks.
3. Set the etl_type=dataObject
4. If this is the first time that the service runs, set the index_created to 0, else it will keep deleting and re-indexing the database for this service.

## The call to access the service is as follows

```http
<hostname>/exist/rest/db/kwantu-resource/etl/external/api.xql?api_key=<api key defined in mysql>&password=<password defined in mysql>&bookmark=<value of the most recently returned bookmark>&limit=<Number of records/documents to return>

// example
https://kwantu.support/exist/rest/db/kwantu-resource/etl/external/api.xql?api_key=ntipCompanyCapabilities&password=ntip&bookmark=53038-g1AAAAFreJzLYWBg4MhgTmEQTM4vTc5ISXIwNDLXMwBCwxygFFMiQ5L8____s5IYGCQV8ahLUgCSSfZQpVIs-JQ6gJTGQ5VK78GnNAGktB5maj8epXksQJKhAUgBVc8HuzeRoPIFEOX7wcpjCCo_AFF-H-yYboLKH0CUg90uUZYFAHiNYpA&limit=10
```