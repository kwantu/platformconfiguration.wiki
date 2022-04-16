[back](https://github.com/kwantu/platformconfiguration/wiki/Installation-Ansible-playbooks)

# Dealing with SElinux limitations

## Check for the selinux status
```
sudo sestatus
...
SELinux status:                 enabled
SELinuxfs mount:                /sys/fs/selinux
SELinux root directory:         /etc/selinux
Loaded policy name:             targeted
Current mode:                   enforcing
Mode from config file:          enforcing
Policy MLS status:              enabled
Policy deny_unknown status:     allowed
Max kernel policy version:      31
```
## Set to permissive mode
```
sudo setenforce permissive
```

