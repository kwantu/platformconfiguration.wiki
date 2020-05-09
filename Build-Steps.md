# Build Steps to follow

## *Stop node before any build

### Upgrade revision 3.x.xx - upgrade to - 4.0.11

1. eXist build
2. Run createIndex service for all communities (without community parameter)
3. Run following insert on mysql

            INSERT INTO `roles` (`roleId`, `roleName`, `description`) VALUES (3, 'Guest', 'Guest');

4. run following npm commands, standing inside "mobile1.8" folder

            npm config set strict-ssl false
            sudo npm install --save gulp-order
            sudo npm install --save gulp-uglify-es
            sudo npm install --save ajv


5. Copy following documents from support server to target prod server's kwantu_configs bucket

            nodeResult_chart1_template
            nodeResult_chart2_template
            nodeResult_chart3_template
            nodeResult_chart4_template

6. Node build.
7. Migration

For recent and favourites files migration

1. Make sure you have updated primary set id for all profile, subprofile and new instance configurations
2. Do config build for community
3. Run following script

https://kwantu.support/exist/rest/db/kwantu-resource/migration/recentFilesUpdate.xq?communityId=<COMMUNITY_ID>

If this service returns a message with an error count on completion, that means some of the configs are still missing...... click on details to check the process id etc.. fix that and run script again...



### Upgrade revision 4.0.11 - upgrade to - 4.0.13

1. npm install string --save
2. Copy following documents from support server to target prod server's kwantu_configs bucket

            nodeResult_chart1_template
            nodeResult_chart2_template
            nodeResult_chart3_template
            nodeResult_chart4_template
            System_Settings


3. Node build


### Upgrade revision 4.0.13 - upgrade to - 4.0.14

1. eXist build
2. Run DDL on MySql

CREATE TABLE `password_requests` (
  `userId` varchar(50) COLLATE utf8_unicode_ci NOT NULL,
  `email` varchar(100) COLLATE utf8_unicode_ci NOT NULL,
  `uuid` varchar(50) COLLATE utf8_unicode_ci DEFAULT NULL,
  `createDate` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `isUsed` tinyint(4) DEFAULT '0',
  KEY `userId` (`userId`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

3. Node build


