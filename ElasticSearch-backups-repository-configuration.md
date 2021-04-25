[back](https://github.com/kwantu/platformconfiguration/wiki/Installation-ElasticSearch-Kibana)

# Configuring backup repositories.

1. First create the directory on the file system
```bash
cd /usr/local/data/
mkdir elastic_backup
chown elasticsearch:elasticsearch elastic_backup
```
2. Then register that in the yaml file
```bash
cd /etc/elasticsearch/
vim elasticsearch.yml

# Insert the following at the bottom of the file
path.repo: ["/usr/local/data/elastic_backup"]
```
Save and restart elasticsearch to pick up the changed file

3. Register the repository in kibana
```
Stack Management
Snapshot and Restore
Repositories
Add repository
Give the unique repository name (eg. "Daily backups")
Select a shared file system option
```