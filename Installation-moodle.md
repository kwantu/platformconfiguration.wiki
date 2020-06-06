[back](https://github.com/kwantu/platformconfiguration/wiki/Installation)

# Install Moodle

## Prepare the server
Ansible scripts are used to initiate the server
```bash
./playbook.sh ntip basic all
where 
ntip = environment
basic = basic role to set up and harden the server
all = hosts in the environment
```

https://www.howtoforge.com/tutorial/how-to-install-moodle-32-on-centos-7/