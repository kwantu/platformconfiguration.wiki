[back](https://github.com/kwantu/platformconfiguration/wiki/Installation)
# Using Ansible to configure new servers and update existing ones

## Ansible playbooks
Ansible is leveraged in order to help get the core services up and running on the required servers. These servers and services will be maintained with Ansible.<br/>
<br/>

For newly provisioned servers there is a level of setup that needs to be done before these servers will be able to be targeted with the Ansible roles defined.<br/>
<br/>

The public ssh key for the user running the Ansible playbooks needs to be present on the remote server in order for the playbook to successfully start and run. Generally a user account and password is given for the newly provisioned server that will have super user access, or alternatively the root password will be provided.<br/>
<br/>

Once the key is uploaded to the server using the remote account Ansible will be able to SSH to that server without providing a password, since password-less certificate based authentication is being leveraged.<br/>
<br/>

Specific playbooks have been written to setup these servers to get them into a standardized state that will allow the subsiquint playbooks to be executed in the manner in which they where intended. These initial playbooks are designed to setup the initial user accounts and change the behaviour of SSH, namely disallowing remote root access and only allowing password-less certificate based authentication.<br/>
<br/>

## Environments
There are the following environments to choose from when running the script. 
1. setup - Only for first time server installations
2. dev - dev server
3. staging - staging server
4. prod - production servers
5. ntip - ntip lmsntip server
<br/>

Within each of these environments, you can choose the following host groups <br/>

1. application: For all functions that need to go to the application server
2. couchdb: for all functions that must to go each of the couchdb servers
3. nginx: for all functions that must go to the server running nginx
4. kibana: for all functions that goes to the reporting server

# Setup a new server using Ansible

1. Go to the environments, and edit environments/setup/hosts file to add the new host to be set up. Clear other hosts that have already been set up.
2. Copy the public keys for the admin user to the new server
```bash
sudo su - admin
ssh-copy-id root@<server ip/fqdn>
```
3. Run the initial setup scripts
```bash
cd ansible
ansible-playbook -i environments/setup/hosts update_admin_key.yml
# The next updates all the packages. It is an optional step and isn't enforced, however it is always recommended to be running the latest patch level on a server. Unless there is a very specific reason this step is highly recommended.
ansible-playbook -i environments/setup/hosts update_host_software.yml 
```
4. Then run the basics playbook to set up all the basics. 
```bash 
./playbook.sh <environment> basics <hosts in the environment> -e "restart_service=true clean_temp=false reboot=false"
```
5. Because SELinux is enabled in this script the new server must be rebooted to take effect.
Login to the 

## Running playbook for specific roles

This will run the "basic" Ansible role against a single host named "servername.domain.co.za" found under the prod environment.
```bash
sudo su - admin
cd ansible
./playbook.sh <environment> <role> <servergroup>
```

This will run the "basic" Ansible role against the host group labelled "test" found under the prod environment.
```bash
sudo su - admin
cd ansible
./playbook.sh prod basics test
```

## Advanced playbook runs tweaking environment variables

With this method the script will accept an additional parameter for defining the state of environment variables at runtime. These values have the ability to override the ones set in the role and thus can be leveraged to do more advanced tasks that generally aren't wanted/expected during normal playbook execution. Each role will have it's 

```bash
sudo su - admin
cd ansible
./playbook.sh prod basics test -e "restart_service=true clean_temp=false"
```

## Detailed table of playbooks
To access the roles that contain the various playbooks.
```bash
sudo su - admin
cd ansible/roles
```

| Name | Function | Tag options |
|----|------|-------|
|BASICS| Basic initial server configuration.| restart_service=true (Restarts the services after running)<br/> clean_temp=false Clears the /tmp/ dir)|
|COUCHDB| Installs Couchdb Setup. Currently 2.3.1 | ??|
|COUCHDB_OPTIMIZE| Set up the optimisation parameters and file limits | ???|
|ELASTIC| Installs Elastic stack and Kibana | -e "elastic_setup=true kibana_setup=true" when setting up a new instance|
|MYSQL| Installs MySQL version 5.7.30 | -e "mysql_harden=true mysql_setup=true" |
|NGINX| Installs Nginx | -e "nginx_setup=true" |
|NODEJS| Installs node js and the core betterdata application | ??? |
|REDIS| Installs Redis | ?? |
|RHEL-CIS| Not sure | ??? |

```
1. Install Couchdb

./playbook.sh prod basics test

prod = environment
basics = role
test = servers in environment?


## FirewallD
### Start Firewalld
```bash
systemctl enable firewalld
systemctl start firewalld
systemctl status firewalld
```
To view currently allowed ports:
firewall-cmd --list-all


[22:36, 5/14/2020] Ryan: firewall-cmd --add-port=6984/tcp --permanent
[22:37, 5/14/2020] Ryan: firewall-cmd --reload

firewall-cmd --add-port=8080/tcp --permanent
firewall-cmd --reload

firewall-cmd --add-port=80/tcp --permanent
firewall-cmd --add-port=443/tcp --permanent
firewall-cmd --add-port=9443/tcp --permanent
firewall-cmd --reload

# install nodejs on application
./playbook.sh prod nodejs application
./playbook.sh prod mysql application
./playbook.sh prod redis application

# install for the first time nginx
./playbook.sh prod nginx nginx -e "nginx_setup=true"

for first time installation
./playbook.sh prod mysql application -e "mysql_harden=true mysql_setup=true"
# If error then remove mysql first.
had to change the default password to s0meP@ssword123



./playbook.sh prod nginx -e "mysql_harden=true mysql_setup=true"

# install couchdb
./playbook.sh prod couchdb couchdb kwantu06.dedicated.co.za
./playbook.sh prod couchdb couchdb kwantu05.dedicated.co.za

to add the db to a local trusted zone
sudo firewall-cmd --zone=trusted --add-source=197.242.147.53/32 --permanent
sudo firewall-cmd --zone=trusted --add-source=154.0.170.230/32 --permanent
sudo firewall-cmd --zone=trusted --add-source=154.0.174.153/32 --permanent

sudo firewall-cmd --zone=trusted --add-source=154.0.170.247/32 --permanent

firewall-cmd --reload

firewall-cmd --add-port=8003/tcp --permanent
firewall-cmd --reload

- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
Congratulations! You have successfully enabled https://kwantu04.kwantu.net

You should test your configuration at:
https://www.ssllabs.com/ssltest/analyze.html?d=kwantu04.kwantu.net
- - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -

IMPORTANT NOTES:
 - Congratulations! Your certificate and chain have been saved at:
   /etc/letsencrypt/live/kwantu04.kwantu.net/fullchain.pem
   Your key file has been saved at:
   /etc/letsencrypt/live/kwantu04.kwantu.net/privkey.pem
   Your cert will expire on 2020-08-13. To obtain a new or tweaked
   version of this certificate in the future, simply run certbot again
   with the "certonly" option. To non-interactively renew *all* of
   your certificates, run "certbot renew"
 - If you like Certbot, please consider supporting our work by:

   Donating to ISRG / Let's Encrypt:   https://letsencrypt.org/donate
   Donating to EFF:                    https://eff.org/donate-le



Appserver: Redis, Mysql, Node, exist-db
kwantu02 197.242.147.53

Nginx:
kwantu00 154.0.170.230

DBCluster
User write: kwantu00 154.0.170.230
Read lucene: kwantu03 154.0.170.247
Node Services: kwantu05 154.0.174.153

Reports: existdb, kibana, elastic
kwantu06 154.0.175.164

DataBackup:
kwantu04 154.0.174.125

```

