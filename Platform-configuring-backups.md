[back](https://github.com/kwantu/platformconfiguration/wiki)
#Platform configuring backups

## Copy the backup scripts into place
```
/usr/local/bin/mysql_local_backup.sh
/usr/local/bin/mysql_check_backup_sizes.sh
/usr/local/bin/lockrun.sh
/usr/local/bin/lockrun
```
Update the password and settings in the scripts.

Create the backup directories
```
mkdir /var/backups
mkdir /var/backups/mysqldumps_offsite
mkdir /var/backups/mysqldumps
```
### Fix MySQL error for information_schema
mysqldump: Couldn't execute 'SELECT /*!40001 SQL_NO_CACHE */ * FROM `GLOBAL_STATUS`': The 'INFORMATION_SCHEMA.GLOBAL_STATUS' feature is disabled; see the documentation for 'show_compatibility_56' (3167)
Sun Jan 17 16:36:28 SAST 2021 - Dumping database 'information_schema' FAILED
To fix it, add the show_compatibility_56 = 1 option to the [mysqld] section of the MySQL configuration file (/etc/mysql/my.cnf).
```
cd /etc
chmod 777 my.cnf

...
[mysqld]
show_compatibility_56 = 1 
...
chmod 400 my.cnf
systemctl restart mysqld
```

## Dropbox-Uploader
https://github.com/andreafabrizi/Dropbox-Uploader



##Duplicity backup
Install
```bash
yum install epel-release -y && yum install duplicity -y
```