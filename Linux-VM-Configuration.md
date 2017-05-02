## Install OpenVPN on CentOS

1. yum install epel-release
1. yum install openvpn -y
1. yum install easy-rsa -y
1. Copy certificates to /etc/openvpn and rename manassasXX.opvn to server.conf.
1. systemctl -f enable openvpn@server.service
1. systemctl start openvpn@server.service

https://www.unixmen.com/install-openvpn-centos-7/