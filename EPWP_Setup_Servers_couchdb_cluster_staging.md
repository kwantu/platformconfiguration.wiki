[back](https://github.com/kwantu/platformconfiguration/wiki/EPWP_Setup)
# Setup the EPWP Staging Cluster Couchdb Servers
## Install and harden the servers using the ansible
This is the first thing to do
## Set the firewall
Then make sure that all the firewall ports are open between cluster servers and the app server

to add the db to a local trusted zone
sudo firewall-cmd --zone=trusted --add-source=10.155.78.114/32 --permanent



sudo firewall-cmd --zone=trusted --add-source=10.155.78.115/32 --permanent
sudo firewall-cmd --zone=trusted --add-source=10.155.78.84/32 --permanent
sudo firewall-cmd --zone=trusted --add-source=10.155.78.80/32 --permanent
sudo firewall-cmd --zone=trusted --add-source=10.155.78.81/32 --permanent

sudo firewall-cmd --reload

sudo firewall-cmd --add-port=8003/tcp --permanent
sudo firewall-cmd --reload

## Then configure the cluster