# Build Steps to follow

To setup new environment refer [here](https://github.com/kwantu/platformconfiguration/wiki/Installation-Nodejs-and-the-Main-Application)

## *Stop node before any build

### Upgrade revision 3.x.xx - upgrade to - 4.0.11

1. eXist build
2. Run createIndex service for all communities (without community parameter)
3. Run following insert on mysql
```code
            INSERT INTO `roles` (`roleId`, `roleName`, `description`) VALUES (3, 'Guest', 'Guest');
```
4. run following npm commands, standing inside "mobile1.8" folder
```code
            npm config set strict-ssl false
            sudo npm install --save gulp-order
            sudo npm install --save gulp-uglify-es
            sudo npm install --save ajv

```
5. Copy following documents from support server to target prod server's kwantu_configs bucket
```code
            nodeResult_chart1_template
            nodeResult_chart2_template
            nodeResult_chart3_template
            nodeResult_chart4_template
```
```json
{
  "_id": "system_settings_to_kwantu.biz",
  "_rev": "9-66041c3c869f9f7f124f820029daeafe",
  "user_ctx": {
    "name": "Administrator",
    "roles": [
      "_admin",
      "_reader",
      "_writer"
    ]
  },
  "source": {
    "headers": {
      "Authorization": "Basic <replace this>"
    },
    "url": "https://kwantu.support:6984/kwantu_configs"
  },
  "target": {
    "headers": {
      "Authorization": "Basic <replace this>"
    },
    "url": "https://kwantu.biz:6984/kwantu_configs"
  },
  "create_target": false,
  "continuous": false,
  "owner": "Administrator",
  "doc_ids": [
    "nodeResult_chart1_template",
    "nodeResult_chart2_template",
    "nodeResult_chart3_template",
    "nodeResult_chart4_template",
    "System_Settings"
  ]
}
```

6. Node build.
7. Migration

For recent and favourites files migration

1. Make sure you have updated primary set id for all profile, subprofile and new instance configurations
2. Do config build for community
3. Run following script

```
https://<servername>/exist/rest/db/kwantu-resource/migration/recentFilesUpdate.xq?communityId=<COMMUNITY_ID>
https://<servername>/exist/rest/db/kwantu-resource/migration/processesFileCleanup.xq?communityId=<COMMUNITY_ID>
```

If this service returns a message with an error count on completion, that means some of the configs are still missing...... click on details to check the process id etc.. fix that and run script again...



### Upgrade revision 4.0.11 - upgrade to - 4.0.13

1. npm install string --save
2. Copy following documents from support server to target prod server's kwantu_configs bucket
```code
            nodeResult_chart1_template
            nodeResult_chart2_template
            nodeResult_chart3_template
            nodeResult_chart4_template
            System_Settings
```

3. Node build


### Upgrade revision 4.0.13 - upgrade to - 4.0.14

1. eXist build
2. Run DDL on MySql
```code
CREATE TABLE `password_requests` (
  `userId` varchar(50) COLLATE utf8_unicode_ci NOT NULL,
  `email` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `uuid` varchar(50) COLLATE utf8_unicode_ci DEFAULT NULL,
  `createDate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `isUsed` tinyint(4) DEFAULT '0',
  KEY `userId` (`userId`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;
```
3. Node build


## Build 4.0.19

### Migration for enabling grids 
1. Migration of recent file adding primaryId
2. Verify primary indicators for subProcessUUID in model.pending section

### Others
3. Processes file - deleted processes migration - Run  /db/kwantu-resource/migration/processesFileCleanup.xq
4. Push create index Xquery service
5. Run create index for f2074118-1a17-4e22-923c-ce22ea047afa
6. Replicate kwantu_geo database
7. Make sure you have c++ version 11+ otherwise install it as below
------------------
19. yum install centos-release-scl
20. yum upgrade --skip-broken
21. yum install -y devtoolset-7
22. scl enable devtoolset-7 bash
23. export CC=/opt/rh/devtoolset-7/root/usr/bin/gcc
24. export CXX=/opt/rh/devtoolset-7/root/usr/bin/g++
--------------------------
8. mkdir ~/glibc_install 
9. cd ~/glibc_install 
10. wget http://ftp.gnu.org/gnu/glibc/glibc-2.14.tar.gz
11. tar zxvf glibc-2.14.tar.gz
12. cd glibc-2.14
13. mkdir build
14. cd build
15. ../configure --prefix=/opt/glibc-2.14
16. make -j4
17. sudo make install
18. export LD_LIBRARY_PATH="/opt/glibc-2.14/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
----------------
24. cd /opt/betterdata-mobile/mobile1.8/
25. npm install pouchdb --save 
26. SQL

```code
ALTER TABLE user_
ADD COLUMN  `lastVisited` datetime DEFAULT '2000-01-01 00:00:00',
ADD COLUMN  `lastDevice` varchar(20) COLLATE utf8_unicode_ci DEFAULT NULL,
ADD COLUMN  `mobile` varchar(20) COLLATE utf8_unicode_ci DEFAULT NULL;

UPDATE user_ SET lastVisited = '2000-01-01 00:00:00';
```

## Build 4.0.20

```code
npm install @hapi/joi
npm install basic-auth
```

## Build 4.0.24

1. Update MySQL Schema
2. eXist code build
3. below commands

```code
npm install -g n
n lts
cd /opt/betterdata-mobile/mobile1.8/
git fetch --all
git reset --hard origin/Production01
npm install --only-prod
```


4. Update Jasper Jars
```code
cd /usr/local/exist/lib
rm -f user/jasperreports*.jar
rm -f user/poi-3*.jar
rm -f user/poi-ooxml-*.jar
rm -f user/commons-beanutils*.jar
rm -f user/com.fasterxml.jackson*.jar
rm -f user/gs.jar
```
5. Copy jars 16+2 from DEV server from following location /Script/build/exist-jars/lib

6. Install fonts

```code
yum install curl cabextract xorg-x11-font-utils fontconfig
yum install https://downloads.sourceforge.net/project/mscorefonts2/rpms/msttcore-fonts-installer-2.6-1.noarch.rpm
```

7. Restart exist server.

8. Node build
