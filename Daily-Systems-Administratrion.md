[back](https://github.com/kwantu/platformconfiguration/wiki)

## 1. Providing access to a user

Create the private and public keys using puttygen.
Save the private key in the user machine, and copy the public key to a location on the server. For this example that place is `/home/willem/nceba_public`

```bash
sudo su -
useradd nceba
cd /home/nceba
mkdir /home/nceba/.ssh
cp /home/willem/nceba_public /home/nceba/.ssh/authorized_keys
chown -R nceba /home/nceba/.ssh
chmod 600 /home/nceba/.ssh/authorized_keys
chmod 700 /home/nceba/.ssh
usermod -a -G wheel nceba
service sshd restart
```