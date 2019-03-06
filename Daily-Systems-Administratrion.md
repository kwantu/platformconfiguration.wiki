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

```bash
[root@sitacen-MnE01 ~]# cd /opt
[root@sitacen-MnE01 opt]# ll
total 72
drwxr-xr-x  3 root    root       23 Feb 27  2018 betterdata-mobile
-rwxr-xr-x  1 root    root      171 Feb 27  2018 buildMobile1.8.sh
drwxr-xr-x. 9 couchdb couchdb   144 Oct 10  2017 couchdb-moved
-rwxr-xr-x  1 root    root       44 Mar 11  2018 openVpn_restart.sh
-rwxr-xr-x  1 root    root      330 Jul  7  2018 rebuildCouchdbIndexes.sh
-rw-r--r--  1 root    root    40042 Feb  5 00:29 rebuildCouchdbIndexes.sh.create.txt
-rw-r--r--  1 root    root     4328 Feb  5 00:29 rebuildCouchdbIndexes.sh.delete.txt
-rwxr-xr-x  1 root    root      199 Feb 27  2018 start_exist.sh
-rwxr-xr-x  1 root    root      104 Feb 28  2018 startNode.sh
-rwxr-xr-x  1 root    root      209 Mar  6  2018 stop_exist.sh

```

### 

## Database server