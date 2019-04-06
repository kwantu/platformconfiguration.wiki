[back to installations ...](https://github.com/kwantu/platformconfiguration/wiki/Installation)

# Core couchdb installation
<a href="http://docs.couchdb.org/en/latest/install/unix.html#installation-using-the-apache-couchdb-convenience-binary-packages" target="_blank">See the official documentation here</a>

1. Enable the Apache CouchDB package repository

In CentOS open the following yum package repository
```bash
sudo vim /etc/yum.repos.d/bintray-apache-couchdb-rpm.repo
```
Place the following text into the repo
```ini
[bintray--apache-couchdb-rpm]
name=bintray--apache-couchdb-rpm
baseurl=http://apache.bintray.com/couchdb-rpm/el$releasever/$basearch/
gpgcheck=0
repo_gpgcheck=0
enabled=1
```

2. Install the Apache CouchDB packages

In RedHat/CentOS run the command:

```bash
$ sudo yum -y install epel-release && yum install couchdb
```

## Now make sure that couchdb is correctly configured

[Configure couchdb installation](https://github.com/kwantu/platformconfiguration/wiki/Installation-Couchdb-Configuration)
