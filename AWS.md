Export a Volume
1. Detach volume
1. Create a new Linux instance and attach the volume
1. Determine device ID

    `fdisk -l`

1. Export volume

    `dd if=/dev/xvdf of=nrtio-export.dd bs=1G`

1. Convert image


    `apt-get install qemu`

    `qemu-img convert -O vmdk nrtio-export.dd nrtio-export.vmdk`
   
1. Split image into smaller sizes
  
    `split -b 3G nrtio-export.vmdk`

1. Recombine

    `cat xa* > nrtio-export.vmdk`