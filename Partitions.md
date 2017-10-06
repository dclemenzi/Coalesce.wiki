# How to add a virtual disk

1. Create Disk
1. fdisk /dev/sdb
1. mkfs -t ext3 /dev/sdb1
1. mount /dev/sdb1 /<path>
1. vim /etc/fstab
1. Add /dev/sdb1 /<path> ext3  defaults 0 1