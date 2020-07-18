[back](https://github.com/kwantu/platformconfiguration/wiki/etl-configuration-scheduler)

# The scheduler

There is a cron that drives the process
```bash
#process the global database changes feed
*/5 * * * * /Script/etl/runAllDBprocess.sh > /dev/null 2>&1

#process the individual etl processes
* * * * * /Script/etl/runETLprocess00.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess01.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess02.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess03.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess04.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess05.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess06.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess07.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess08.sh > /dev/null 2>&1
* * * * * /Script/etl/runETLprocess09.sh > /dev/null 2>&1
```

This execute the script in the /Script/etl folder with the following content
```bash

```
