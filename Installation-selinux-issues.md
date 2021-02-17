[back](https://github.com/kwantu/platformconfiguration/wiki/Installation/)

## If there is an install issue with mysql
```bash
# To check the current selinux contexts applied to files/folders
ls -halZ /usr/local/data/
# Add the mysqld_db_t context to the folder and all subdirectories and files
semanage fcontext -a -t mysqld_db_t "/usr/local/data(/.*?)"
# Ensure the new context definitions are applied to the new folder
restorecon -Rv  /usr/local/data/

# Verify that the new context has applied correctly
ls -halZ /usr/local/data/

```