[back to install](https://github.com/kwantu/platformconfiguration/wiki/Installation)

# Installation Zabbix agent - 5
Note that we are using Zabbix 5
<br/>
https://computingforgeeks.com/install-and-configure-zabbix-agent-on-centos/
<br/>
https://www.zabbix.com/download?zabbix=5.0&os_distribution=centos&os_version=7&components=agent&db=&ws=
<br/>
## Step 1: Add Zabbix repository. 
To add Zabbix repository run 
```bash
rpm -Uvh https://repo.zabbix.com/zabbix/5.0/rhel/7/x86_64/zabbix-release-5.0-1.el7.noarch.rpm
yum clean all 
```

## Step 2: Install Zabbix agent.

```bash
yum install zabbix-agent
```

## Step 3: Configure Zabbix.

Zabbix agent configuration is /etc/zabbix/zabbix_agentd.conf. Edit

```bash
sudo vim /etc/zabbix/zabbix_agentd.conf
# On line 97 - Specify Zabbix server IP Address
Server=192.168.10.2
# On line 138 - Specify Zabbix server ( For active checks)
ServerActive=192.168.10.2
# On line 150 - Set server hostname reported by Zabbix agent
Hostname=<name for the host on zabbix>

## Step 4: Restart and Enable Zabbix agent.
```bash
yum install zabbix-agent
systemctl restart zabbix-agent
systemctl enable zabbix-agent 
```