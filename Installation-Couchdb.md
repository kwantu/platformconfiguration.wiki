[back to installations ...](https://github.com/kwantu/platformconfiguration/wiki/Installation)

# Core couchdb installation
<a href="http://docs.couchdb.org/en/latest/install/unix.html#installation-using-the-apache-couchdb-convenience-binary-packages" target="_blank">See the official documentation here</a>

1.1.1.1. Enabling the Apache CouchDB package repository

CentOS: Place the following text into /etc/yum.repos.d/bintray-apache-couchdb-rpm.repo:

[bintray--apache-couchdb-rpm]
name=bintray--apache-couchdb-rpm
baseurl=http://apache.bintray.com/couchdb-rpm/el$releasever/$basearch/
gpgcheck=0
repo_gpgcheck=0
enabled=1

1.1.1.2. Installing the Apache CouchDB packages

RedHat/CentOS: Run the command:

```bash
$ sudo yum -y install epel-release && yum install couchdb
```

## Now make sure that couchdb is correctly configured

[Configure couchdb installation](https://github.com/kwantu/platformconfiguration/wiki/Installation-Couchdb-Configuration)
