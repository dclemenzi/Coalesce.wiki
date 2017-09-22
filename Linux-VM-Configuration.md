## Install OpenVPN on CentOS

1. yum install epel-release
1. yum install openvpn -y
1. yum install easy-rsa -y
1. Copy certificates to /etc/openvpn and rename manassasXX.opvn to server.conf.
1. systemctl -f enable openvpn@server.service
1. systemctl start openvpn@server.service

https://www.unixmen.com/install-openvpn-centos-7/

## Install Apache

1. yum install httpd -y
1. chkconfig httpd on
1. service start httpd
1. /var/www/html

## Adding Partition

1. fdisk -l
1. fdisk /dev/sd<X>
1. n - create partition
1. Use Defaults
1. w - write partition
1. mkfs.ext4 /dev/sd<X>1
1. Add following to /etc/fstab

    /dev/sdb1               /u02           ext4    defaults        1 2


http://www.vitalsofttech.com/add-disk-storage-to-oracle-virtualbox-with-linux/

