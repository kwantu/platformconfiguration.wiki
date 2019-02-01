[back to the installation page]

## ​Issue with resources limites on couchdb
Some assistance can be found in the following pages:
* https://stackoverflow.com/questions/41103624/emfile-error-running-couchdb-on-ubuntu-16
* https://stackoverflow.com/questions/39506149/ubuntu-16-04-systemd-redis-issues-with-ulimit/39506150#39506150


**1. Increase the ulimits**



**2. Increase number of Erlang connections allowed**

Even if you’ve increased the maximum connections CouchDB will allow, the Erlang runtime system will not allow more than 1024 connections by default. Adding the following directive to `/opt/couchdb/etc/default/couchdb` (or equivalent) will increase this limit (in this case to 4096):<br>
```bash
export ERL_MAX_PORTS=4096
```
Set CouchDB logging level to warning via settings panel.
Max_churn = 200
Max_jobs = 1000

**​3​ Port and security considerations**

Please note that to secure that site we have currently blocked outside contact to the server on port 5984 via localhost only. We need to review how that will affect the replication to pouchdb  still. Please advise.
For the moment, please use ssh-tunnel to access that port as localhost. (Essentially similar to the way we have to connect to mySql)


**4 Reduce the default TIME_WAIT value**

See a description here http://www.linuxbrigade.com/reduce-time_wait-socket-connections/

```bash
echo 30 > /proc/sys/net/ipv4/tcp_fin_timeout
echo 1 > /proc/sys/net/ipv4/tcp_tw_recycle
echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse
```

On different distributions this will be in different places. Centos then added below in /etc/sysctl.conf, but in some redhat distributions create a file in `/usr/lib/sysctl.d` called `kwantu.conf` with the following content:<br>

```bash
# Decrease TIME_WAIT seconds
net.ipv4.tcp_fin_timeout = 30
 
# Recycle and Reuse TIME_WAIT sockets faster
net.ipv4.tcp_tw_recycle = 1
net.ipv4.tcp_tw_reuse = 1
```