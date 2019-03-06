[back](https://github.com/kwantu/platformconfiguration/wiki)

## 1. Providing access to a user

Create the private and public keys using puttygen.
Save the private key in the user machine, and copy the public key to a location on the server. For this example that place is `/home/willem/nceba_public`

```bash
sudo su -
useradd nceba
cd /home/nceba
mkdir /home/nceba/.ssh
cp /home/willem/nceba_public /home/nceba/.ssh/authorized_keys
chown -R nceba /home/nceba/.ssh
chmod 600 /home/nceba/.ssh/authorized_keys
chmod 700 /home/nceba/.ssh
usermod -a -G wheel nceba
service sshd restart
```

# Stopping and starting services
## Application server
The following services are running:

### betterdata-mobile: application directory
### openVpn_restart.sh: Script to start our internal vpn
This is only used for remote support if needed. 
### rebuildCouchdbIndexes.sh: Script to automatically reindex the database
This script will run a procedure that will re-index all the database server couchdb databases. Note that this might affect users so should be run after hours. It writes the results into the two files
rebuildCouchdbIndexes.sh.delete.txt
rebuildCouchdbIndexes.sh.create.txt
### startNode.sh: Restarts the app, and does a build if there has been changes.
### start_exist.sh / stop_exist.sh: Scripting engine with db server, and the reporting server.
To stop: `./stop_exist.sh`<br>
Once stopped, then make sure that the service stopped completely<br>
`ps -ef | grep exist` <br>
If there are any instances running stop with kill -9 <pid>
To Start: `sh ./start_exist.sh &`



## Database server