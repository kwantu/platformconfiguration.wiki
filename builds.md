[back](https://github.com/kwantu/platformconfiguration/wiki)
# Builds

### Builds up to 3.0.23
1. eXist build.
2. Please run following attached (tables.sql) sql statements on all mysql servers.
3. inside   /opt/couchdb/etc/local.ini under section
```ini
[httpd]
;add line below
changes_timeout = 300000
```
4. restart CouchDB
5. Clear Redis data
6. Clear kwantu_transactions table.
7. Migrate System_Settings in the configs bucket
8. Run script   https://<SERVER>/exist/rest/db/kwantu-resource/api/build-script-23.xq
9. Do config builds (EPWP and others as needed)7. Node build
10. Do node build



