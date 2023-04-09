[back...]((https://github.com/kwantu/platformconfiguration/wiki/Installation)

#Setup new server disks

https://www.howtoforge.com/linux_lvm

## First use LVM to create Physical volumes of the disk drives

View the physical volumes on the devices attached to the server
```
 fdisk -l

>>>

/dev/sda: 107.4 GB, 107374182400 bytes, 209715200 sectors
/dev/sdb: 214.7 GB, 214748364800 bytes, 419430400 sectors
/dev/sdc: 214.7 GB, 214748364800 bytes, 419430400 sectors

From Afrihost these volumes would already be formatted, but you can use 

fdisk /dev/sdb

if /dev/sdb doesn't contain a valid partition table
```

## Then prepare the drives for LVM 
We need to create partitions on them

```
vgcreate fileserver /dev/sdb1 /dev/sdc1

>>>

WARNING: ext4 signature detected on /dev/sdb1 at offset 1080. Wipe it? [y/n]: y
  Wiping ext4 signature on /dev/sdb1.
WARNING: ext4 signature detected on /dev/sdc1 at offset 1080. Wipe it? [y/n]: y
  Wiping ext4 signature on /dev/sdc1.
  Physical volume "/dev/sdb1" successfully created.
  Physical volume "/dev/sdc1" successfully created.
```

You can view the physical volumes created

```
pvdisplay

>>>>

  --- Physical volume ---
  PV Name               /dev/sda3
  VG Name               vg00
  PV Size               <99.66 GiB / not usable 4.00 MiB
  Allocatable           yes (but full)
  PE Size               4.00 MiB
  Total PE              25511
  Free PE               0
  Allocated PE          25511
  PV UUID               pz1xB6-9698-u20k-CKXf-Zhhh-ad4L-pdJK0a

  "/dev/sdb1" is a new physical volume of "<200.00 GiB"
  --- NEW Physical volume ---
  PV Name               /dev/sdb1
  VG Name
  PV Size               <200.00 GiB
  Allocatable           NO
  PE Size               0
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               UsNlyT-sc5k-b39f-7RE6-lOX0-8QlQ-Kty9xy

  "/dev/sdc1" is a new physical volume of "<200.00 GiB"
  --- NEW Physical volume ---
  PV Name               /dev/sdc1
  VG Name
  PV Size               <200.00 GiB
  Allocatable           NO
  PE Size               0
  Total PE              0
  Free PE               0
  Allocated PE          0
  PV UUID               0FcMmk-1QJw-OpTx-Iwwu-EHUp-zxRw-4HzONz
```

