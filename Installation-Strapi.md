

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


 yum group install "Development Tools"

yum install gcc gcc-c++ kernel-devel make

http://localhost:1337/admin

firewall-cmd --add-port=1337/tcp --permanent
firewall-cmd --reload
