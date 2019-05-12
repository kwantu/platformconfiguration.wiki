[back to main page ...]()

## Starting and stopping the database service
1. Log in as sys user and start sqlplus. Go to the server as root, and sudo su oracle. In the oracle user home directory there is a `startSQLplus.sh` script that will initate the process.

```bash
export ORACLE_HOME=/u01/app/oracle/product/11.2.0/dbhome_1
export PATH=${PATH}:${ORACLE_HOME}/bin
export ORACLE_SID=orcl
sqlplus / as sysdba
```
* To find the oracle home directory
```
ps -ef | grep ORACLE_HOME
/u01/app/oracle/product/11.2.0/dbhome_1 
``` 
* To check if the ORACLE_SID is set
echo ${ORACLE_SID}

* To Change to the oracle user
sudo su oracle

* To Start SQLplus
```bash
./start.sh
```

2. Check and start the listener
```bash
find . -name lsnrctl
/u01/app/oracle/product/11.2.0/dbhome_1/bin/lsnrctl
# add to the path
export PATH=$PATH:/u01/app/oracle/product/11.2.0/dbhome_1/bin
# find the status
lsnrctl status

LSNRCTL for Linux: Version 11.2.0.1.0 - Production on 12-MAY-2019 20:31:51

Copyright (c) 1991, 2009, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=IPC)(KEY=EXTPROC1521)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 11.2.0.1.0 - Production
Start Date                08-MAY-2019 03:23:06
Uptime                    4 days 17 hr. 8 min. 45 sec
Trace Level               off
Security                  ON: Local OS Authentication
SNMP                      OFF
Listener Parameter File   /u01/app/oracle/product/11.2.0/dbhome_1/network/admin/listener.ora
Listener Log File         /u01/app/oracle/diag/tnslsnr/dpwepwporacle01/listener/alert/log.xml
Listening Endpoints Summary...
  (DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(KEY=EXTPROC1521)))
  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=10.155.78.99)(PORT=1521)))
The listener supports no services
The command completed successfully

# Start the listener
lsnrctl start








CREATE OR REPLACE DIRECTORY XMLSRCCLOBDIR AS '/usr/local/xmldata';
GRANT ALL ON DIRECTORY XMLSRCCLOBDIR TO epwp3;
COMMIT;

===============
Shutdown
===============

shutdown immediate;

OR

shutdown abort;


## Start the Oracle database


===============
Archivelog
===============

/u01/app/oracle/admin/orcl/pfile
/u01/app/oracle/admin/orcl/pfile

SQL> startup mount
ORACLE instance started.

Total System Global Area  184549376 bytes
Fixed Size                  1300928 bytes
Variable Size             157820480 bytes
Database Buffers           25165824 bytes
Redo Buffers                 262144 bytes
Database mounted.

SQL> alter database archivelog;
Database altered.
alter database noarchivelog;

SQL> alter database open;
Database altered.

==========================
The database create script
==========================

 	 
Create Oracle Database Syntax

Here are several ways to manually issue the "create database" syntax for Oracle:

    EXTREMELY minimal Oracle database creation script

    OMF minimal manual create Oracle database syntax

    Standard Oracle: create Oracle database syntax
     

EXTREMELY minimal manual Oracle database creation script

 

1.  Set your ORACLE_SID

 

export ORACLE_SID=test

export ORACLE_HOME=/path/to/oracle/home

 

2.  Create a minimal init.ora

 
# $ORACLE_HOME/dbs/init<sid>.ora
 
control_files = (/path/to/control1.ctl,/path/to/control2.ctl,/path/to/control3.ctl)
undo_management = AUTO
undo_tablespace = UNDOTBS1
db_name = test
db_block_size = 8192
sga_max_size = 1073741824 #one gig
sga_target = 1073741824 #one gig

 

3.  Create a password file

 

$ORACLE_HOME/bin/orapwd file=$ORACLE_HOME/dbs/pwd<sid>.ora password=oracle entries=5

 

4.  Start the instance

 

sqlplus / as sysdba

startup nomount

 

5.  Create the database

 
create database epwp3
logfile group 1 ('/path/to/redo1.log') size 100M,
        group 2 ('/path/to/redo2.log') size 100M,
        group 3 ('/path/to/redo3.log') size 100M
character set WE8ISO8859P1
national character set utf8
datafile '/path/to/system.dbf' size 500M autoextend on next 10M maxsize unlimited extent management local
sysaux datafile '/path/to/sysaux.dbf' size 100M autoextend on next 10M maxsize unlimited
undo tablespace undotbs1 datafile '/path/to/undotbs1.dbf' size 100M
default temporary tablespace temp tempfile '/path/to/temp01.dbf' size 100M;



select file_id,
    'yes' as empty
  from dba_data_files df
  where not exists
   (select null
    from dba_extents e
    where e.tablespace_name = df.tablespace_name
      and e.file_id = df.file_id);
	  
select * from dba_data_files where fileid = 7;	  