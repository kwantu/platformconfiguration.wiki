[back](https://github.com/kwantu/platformconfiguration/wiki/Installation)
# Installation

https://activemq.apache.org/installation.html

## Install java 11

```
sudo yum update
yum install java-11-openjdk-devel
sudo update-alternatives --config java
```

## activemq

```
cd /opt
wget https://archive.apache.org/dist/activemq/5.17.0/apache-activemq-5.17.0-bin.tar.gz
tar -xvzf apache-activemq-5.17.0-bin.tar.gz 
mv apache-activemq-5.17.0 apache-activemq
----

### Create the service

```

vim /usr/lib/systemd/system/activemq.service




after this make activemq as systemctl service

with name activemq

inside amq/conf folder
there is a file 
jetty-realm.properties
 where we have user credentials stored

for staging I did


admin: s0meP@ssword123, admin
Mq7BS0Sb9CjOwcKBHk: Mq7BS0Sb9Cj0wcKBHk, user


let's keep same on prod


order is 
# username: password [,rolename ...]