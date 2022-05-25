[back](https://github.com/kwantu/platformconfiguration/wiki)

## Error in yum when you had to kill a process
```batch
$ mv /var/lib/rpm/__db* /tmp/
$ rpm --rebuilddb
$ yum clean all
```