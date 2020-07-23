
 yum group install "Development Tools"

yum install gcc gcc-c++ kernel-devel make

http://localhost:1337/admin

firewall-cmd --add-port=1337/tcp --permanent
firewall-cmd --reload
