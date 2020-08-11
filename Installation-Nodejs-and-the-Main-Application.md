[back to Installation](https://github.com/kwantu/platformconfiguration/wiki/Installation)

## Enable yum to run behind the proxy for DPW
This can be easily achieved with yum config file “/etc/yum.conf“. Under main section define the proxy settings like below:
```bash
vim /etc/yum.conf
...
[main]
proxy=http://10.123.227.33:3128
https-proxy=http://10.123.227.33:3128

```

## Install Node (Version 9.4.0)

First install the node application

```bash
cd /opt
mkdir betterdata-mobile
cd betterdata-mobile
```
Then install the betterdata app from github
```bash
git clone https://kwantuBuildUser:SOD96BRu1FcN@github.com/kwantu/mobile1.8.git
```
Note if there is a proxy server present, then tell github where to find it.
```bash
#DRDLR
git config --global http.proxy http://10.131.100.135:3128
#DPW
git config --global http.proxy http://10.123.227.33:3128
```
Then install npm<br>
```bash
yum install npm
```
Once again, if there is a proxy then tell npm where to find it.<br>
```bash
#DRDLR
npm config set proxy http://10.131.100.135:3128
#DPW
npm config set proxy http://10.123.227.33:3128
npm config set https-proxy http://10.123.227.33:3128
npm config set strict-ssl false
```

TO INSTALL GLIBC on centos6
-----------------------------------

mkdir ~/glibc_install

cd ~/glibc_install

wget http://ftp.gnu.org/gnu/glibc/glibc-2.14.tar.gz

tar zxvf glibc-2.14.tar.gz

cd glibc-2.14

mkdir build

cd build

../configure --prefix=/opt/glibc-2.14

make -j4

sudo make install

export LD_LIBRARY_PATH="/opt/glibc-2.14/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"


INSTALL devtoolset-7 for C++11
----------------------------------------

yum install centos-release-scl

yum upgrade

yum install -y devtoolset-7

scl enable devtoolset-7 bash

export CC=/opt/rh/devtoolset-7/root/usr/bin/gcc

export CXX=/opt/rh/devtoolset-7/root/usr/bin/g++

## Now we install all the node packages needed in npm
```bash

cd /opt/betterdata-mobile/mobile1.8

npm install -g bower
npm install -g gulp
npm install -g pm2
npm install --only=prod
bower install --allow-root

```
## System performance setup - To run on servers hosting CouchDB

To run on servers hosting CouchDB

1. Run following commands... 

echo 30 > /proc/sys/net/ipv4/tcp_fin_timeout
echo 1 > /proc/sys/net/ipv4/tcp_tw_recycle
echo 1 > /proc/sys/net/ipv4/tcp_tw_reuse


2. Then add below in    /etc/sysctl.conf

net.ipv4.tcp_fin_timeout = 30
net.ipv4.tcp_tw_recycle = 1
net.ipv4.tcp_tw_reuse = 1

3. Set nginx timeout settings to 10 minutes
4. Set nginx max doc size to 200M following below:
 
/etc/nginx/conf.d/kwantu_80.conf:        client_max_body_size 200M;
/etc/nginx/conf.d/kwantu_9443.conf:        client_max_body_size 200M;
/etc/nginx/conf.d/kwantu_443.conf:        client_max_body_size 200M;
/etc/nginx/proxy_default.conf:          client_max_body_size    200m;
   
Set timeout to 10 min in /etc/nginx/proxy_default.conf

proxy_connect_timeout   10m;
proxy_send_timeout      10m;
proxy_read_timeout      10m;

5. service nginx reload

```
If you have a problem with bower requiring a proxy server then create the following `.bowerrc` is next to the `bower.json`. And if there is no .bowerrc file near the bower.json file, you can create one by yourself.

```bash
vim /opt/betterdata-mobile/mobile1.8/.bowerrc
```
Insert the following lines
```js
#for EPWP
{
    "proxy":"http://10.123.227.33:3128",
    "https-proxy":"http://10.123.227.33:3128"
}
```

## Prepare to start the application
We need to update the startup script to make sure that it will pull the correct version of the built application. And then start it and monitor the logs to make sure that it starts. 
But before we do that, we need to complete the DB server installation.
```bash
cd /opt/betterdata-mobile/mobile1.8 
sh /opt/betterdata-mobile/mobile1.8/installation/build.sh PROD01
tail -f ~/.pm2/logs/mobile1-8-out-0.log
```
Note that the parameter 'PROD01' should be the correct one for the version of the code that you are running.

Once server is up we need to run
1. create index service for all communities
2. Publish community configuration for 29000 community
3. set build access to 38 user to 0
4. Run clearOutAllOldWorkers.xq for communities
5. Run _tools/updatePermissions.xq on new exist to set public services access.


DEV - Development build <br>
PROD01 - Production build <br>
EPWPRS - EPWPRS build <br>
DRDLR - DRDLR buiild <br>
...

To stop the application
```bash
pm2 stop all
```


