## Install OpenVPN on CentOS

yum install epel-release
yum install openvpn -y
yum install easy-rsa -y

Copy certificates to /etc/openvpn and rename manassasXX.opvn to server.conf.

systemctl -f enable openvpn@server.service
systemctl start openvpn@server.service

https://www.unixmen.com/install-openvpn-centos-7/