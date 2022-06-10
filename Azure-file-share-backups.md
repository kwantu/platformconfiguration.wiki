[back](https://github.com/kwantu/platformconfiguration/wiki/Installation)

# Using Azure as a file share backup

sudo yum install cifs-utils 


### Add the azure cli
```
echo -e "[azure-cli]
name=Azure CLI
baseurl=https://packages.microsoft.com/yumrepos/azure-cli
enabled=1
gpgcheck=1
gpgkey=https://packages.microsoft.com/keys/microsoft.asc" | sudo tee /etc/yum.repos.d/azure-cli.repo
```

###
```
sudo yum install azure-cli
```