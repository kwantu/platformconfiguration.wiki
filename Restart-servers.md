[back](https://github.com/kwantu/platformconfiguration/wiki/)
# Restart servers

## Make sure that the firewall is up
### Firewalld
```bash
systemctl status firewalld
-----returns-----
● firewalld.service - firewalld - dynamic firewall daemon
   Loaded: loaded (/usr/lib/systemd/system/firewalld.service; enabled; vendor preset: enabled)
   Active: inactive (dead)
     Docs: man:firewalld(1)
```
In addition, check if firewall-cmd can connect to the daemon by entering the following command:
```bash
firewall-cmd --state 
-----returns-----
running
-----if----------
not running
-----then--------
systemctl start firewalld
systemctl enable firewalld
systemctl status firewalld
```

