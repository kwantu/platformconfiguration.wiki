[back](https://github.com/kwantu/platformconfiguration/wiki/Installation)
# Ansible playbooks

Ansible is leveraged in order to help get the core services up and running on the required servers. These servers and services will be maintained with Ansible.

For newly provisioned servers there is a level of setup that needs to be done before these servers will be able to be targeted with the Ansible roles defined.

The public ssh key for the user running the Ansible playbooks needs to be present on the remote server in order for the playbook to successfully start and run. Generally a user account and password is given for the newly provisioned server that will have super user access, or alternatively the root password will be provided.

Once the key is uploaded to the server using the remote account Ansible will be able to SSH to that server without providing a password, since password-less certificate based authentication is being leveraged.

Specific playbooks have been written to setup these servers to get them into a standardized state that will allow the subsiquint playbooks to be executed in the manner in which they where intended. These initial playbooks are designed to setup the initial user accounts and change the behaviour of SSH, namely disallowing remote root access and only allowing password-less certificate based authentication.

Setup additional hosts for Ansible
----------------------------------
sudo su - admin
copy-ssh-id root@<server ip/fqdn>
cd ansible
ansible-playbook -i environments/setup/hosts update_admin_key.yml
ansible-playbook -i environments/setup/hosts update_host_software.yml <-- This is an optional step and isn't enforced, however it is always recommended to be running the latest patch level on a server. Unless there is a very specific reason this step is highly recommended.

Running playbook for specific roles
-----------------------------------
This will run the "basic" Ansible role against a single host named "servername.domain.co.za" found under the prod environment.
./playbook.sh prod basics servername.domain.co.za

This will run the "basic" Ansible role against the host group labelled "test" found under the prod environment.
./playbook.sh prod basics test

Advanced playbook runs tweaking environment variables
-----------------------------------------------------\
With this method the script will accept an additional parameter for defining the state of environment variables at runtime. These values have the ability to override the ones set in the role and thus can be leveraged to do more advanced tasks that generally aren't wanted/expected during normal playbook execution. Each role will have it's 

./playbook.sh prod basics test -e "restart_service=true clean_temp=false"
