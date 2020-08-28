

## Install Mongodb

https://strapi.io/documentation/3.0.0-beta.x/guides/databases.html#mongodb-installation
https://docs.mongodb.com/manual/tutorial/install-mongodb-on-red-hat/

Create a yum repo file so that you can install MongoDB directly using yum:
```
vim /etc/yum.repos.d/mongodb-org-4.4.repo

[mongodb-org-4.4]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.4/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-4.4.asc

sudo yum install -y mongodb-org
## note that package seemed broken, the following worked.
sudo yum install -y mongodb-org-4.4.0 mongodb-org-server-4.4.0 mongodb-org-shell-4.4.0 mongodb-org-mongos-4.4.0 mongodb-org-tools-4.4.0
sudo yum install -y mongodb-database-tools
```
### Create the location of the data files:
```
mkdir /usr/local/data/mongo
chown mongod:mongod /usr/local/data/mongo
```
Then point the /etc/mongod.conf to this location

### Start mongo
```
systemctl start mongod
```
### Restore the database
```
mongorestore --db cms /usr/local/data/cms
```

# Install Strapi
## Make sure that node is running version 12.8
Install with nvm
https://itnext.io/nvm-the-easiest-way-to-switch-node-js-environments-on-your-machine-in-a-flash-17babb7d5f1b
1. in root user wget https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh
2. chmod 755 install.sh
3. ./install.sh
4. install node version 12.8 nvm install 12.8

## make sure that the dev tools for Centos are installed

yum group install "Development Tools"

yum install gcc gcc-c++ kernel-devel make

## Then install Strapi
```
mkdir /opt/kwantuCMS
cd /opt/kwantuCMS

git clone https://github.com/kwantu/cms.git

? Choose your installation type Custom (manual settings)
? Choose your default database client
  sqlite
  postgres
  mysql
❯ mongo

? Choose your default database client mongo
? Database name: cms
? Host: 127.0.0.1
? +srv connection: false
? Port (It will be ignored if you enable +srv): 27017
? Username:
? Password:
? Authentication database (Maybe "admin" or blank): admin
? Enable SSL connection: No




http://localhost:1337/admin

firewall-cmd --add-port=1337/tcp --permanent
firewall-cmd --reload
