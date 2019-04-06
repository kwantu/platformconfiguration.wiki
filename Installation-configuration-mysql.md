[back](https://github.com/kwantu/platformconfiguration/wiki/Installation)

## Install (If not already done)

We will use the yum installer, but we need to configure the repository first.

```bash
vim /etc/yum.repos.d/mysql-community.repo

Add the following lines into that file:

# Enable to use MySQL 5.6
[mysql56-community]
name=MySQL 5.6 Community Server
baseurl=http://repo.mysql.com/yum/mysql-5.6-community/el/6/$basearch/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-mysql

Then run the install

sudo yum install mysql-community-server

To start:
service mysqld start

Set the root password by editing the .my.cnf file in the root user.
sudo vim /root/.my.cnf

Insert the following lines:

[client]
user=root
password=somepassword

```


## Set the configuration details
The settings for the MySQL database is kept in the `/etc/my.cnf` file. <br>

1. Firstly, you will need to set the permissions on the file to something that is write-able, and then edit it with a text editor. We use `vim`.
```bash
sudo chmod 777 /etc/my.cnf
vim /etc/my.cnf
```
2. Now update the details as follows: <br>

```ini
# Ansible managed: ( not {time,uid,host}stamped to avoid needless restart triggering )
# Manual customization of this file is not recommended.

[mysqld]
datadir=/var/lib/mysql
socket=/var/lib/mysql/mysql.sock
user=mysql
bind-address = 127.0.0.1


# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
#
# # Recommended in standard MySQL setup
# #sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES
character-set-server = utf8

default-storage_engine = innodb
lower_case_table_names = 1
max_allowed_packet = 3000M
table_cache = 4096
join_buffer_size = 2048
sort_buffer_size = 10M
net_buffer_length = 10M
read_buffer_size = 10M
read_rnd_buffer_size = 14M
myisam_sort_buffer_size = 64M
query_cache_size= 2048M
thread_cache_size=128
thread_concurrency = 16
max_connections=1000
innodb_buffer_pool_size = 5120M
innodb_additional_mem_pool_size = 20M

[mysqld_safe]
log-error=/var/log/mysqld.log
pid-file=/var/run/mysqld/mysqld.pid

[mysqldump]
max_allowed_packet = 500M
```
3. Set the file permissions back to read only and restart the database deamon
```bash
sudo chmod 400 /etc/my.cnf
service mysqld restart
```
