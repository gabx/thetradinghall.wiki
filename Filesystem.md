# filesystem #

<!-- TOC -->

- [filesystem](#filesystem)
    - [System physical drives](#system-physical-drives)
    - [Partition scheme](#partition-scheme)
    - [Initial SSD drive set up](#initial-ssd-drive-set-up)
        - [SSD memory cell clearing](#ssd-memory-cell-clearing)
            - [Step 1 - Check if drive security is frozen](#step-1---check-if-drive-security-is-frozen)
            - [Step 2 - Enable security](#step-2---enable-security)
            - [Step 3 - Issue the ATA Secure Erase command](#step-3---issue-the-ata-secure-erase-command)
    - [SSD partitioning](#ssd-partitioning)
        - [Partition alignement](#partition-alignement)
            - [Modern method - Using GPT](#modern-method---using-gpt)
    - [HD partitioning](#hd-partitioning)
    - [Make filesystem](#make-filesystem)
        - [1- Bcache](#1--bcache)
            - [Management](#management)
        - [2 - Dmcrypt + LUKS](#2---dmcrypt--luks)
            - [Configure LUKS partition](#configure-luks-partition)
            - [Unlock/Mapp LUKS partition](#unlockmapp-luks-partition)
        - [3- Make Btrfs on Luks encrypted sdd4](#3--make-btrfs-on-luks-encrypted-sdd4)
        - [Make Btrfs on SSD partition sdb1](#make-btrfs-on-ssd-partition-sdb1)
        - [Create subvolume](#create-subvolume)
    - [Mount option](#mount-option)
        - [SSD](#ssd)
            - [TRIM](#trim)
            - [Use of tmpfs](#use-of-tmpfs)
            - [Disable CoW for Data Base](#disable-cow-for-data-base)
    - [FSTAB](#fstab)
        - [Btrfs](#btrfs)
        - [SSD](#ssd-1)
    - [Crypttab](#crypttab)
    - [Resources](#resources)

<!-- /TOC -->

## System physical drives ##
* one `OCZ-VERTEX2 3.5` SSD 110 G : `/dev/sdb`
* one `WDC WD20NPVX-00EA4T0` external HD 568 G : `/dev/sdd`

## Partition scheme ##
* a _btrfs_ HD partition for miscellaneous data
* a _btrfs_ HD partition for DB, with one layer:
    1. a _backing device_. This partition on a HDD will be cached by a _cached device_
* a SSD _Btrfs_ partition for the OS
* a SSD _bacaches_ partition for caching

_**Note:**_
* some articles recommend building **btrfs filesystem** on top of LVM partitions. This is a non sense and shall be avoid.
* **the use of bcache on Btrfs has been reported to lead to file corruption. This setting is considered hazardous, thus a tight backup policy is implemented**.
* By default, btrfs performs **CoW** (Copy on Write)for all files, at all times.This can negatively affect performance with large files and it is recommended to disable CoW for database files.


## Initial SSD drive set up ##
### SSD memory cell clearing ###
It will reset SSD's cells to the same virgin state they were manufactured.

#### Step 1 - Check if drive security is frozen ####
```
# hdparm -I /dev/sdb
.....................
Security:
		supported
	not	enabled
	not	locked
		frozen
```

If the command output shows "frozen" as above, one cannot continue. In this case, we must _suspend_ the disk first.
`# systemctl suspend`
On resume, the `hdparm`command will show the device is marked as `not frozen`.
#### Step 2 - Enable security ####
Choose any password as it is only temporary. The password will at least be set back to NULL.

`# hdparm --user-master u --security-set-pass Trollolo /dev/sdb`
When issuing again the `# hdparm -I /dev/sdb` command, output shall now display `enabled`.
```
Security:
		supported
		enabled
	not	locked
	not	frozen
	not	expired: security count
		supported: enhanced erase
        Security level high
	400min for SECURITY ERASE UNIT. 400min for ENHANCED SECURITY ERASE UNIT.
```

#### Step 3 - Issue the ATA Secure Erase command ####
`# hdparm --user-master u --security-erase Trollolo /dev/sdb`

The drive shall now be erased. The output of the `# hdparm -I /dev/sdb`command will look like this:
```
Security:
		supported
	not	enabled
	not	locked
	not	frozen
	not	expired: security count
		supported: enhanced erase
	400min for SECURITY ERASE UNIT. 400min for ENHANCED SECURITY ERASE UNIT.
```

## SSD partitioning ##

### Partition alignement ###
In past, proper alignment required manual calculation and intervention when partitioning. We will use one partition for our root filesystem.

#### Modern method - Using GPT ####
Partitions are [GUID Partition Tables](https://wiki.archlinux.org/index.php/GUID_Partition_Table). Using __GPT__, the utility for editing the partition table is called _gdisk_.

```
# gdisk /dev/sdb
............................................................
Disk /dev/sdb: 224674128 sectors, 107.1 GiB
   1            2048       167774207   80.0 GiB    8300  poppy-root
   2       167774208       224674094   27.1 GiB    8300  poppy-cache
```
Ensure our partition is aligned:
```
# blockdev --getalignoff /dev/sdb
0
```

_**Note:**_
* _poppy-root_ hosts the OS
* _poppy-cache_ is the caching partition


## HD partitioning ##

```
# gdisk /dev/sdd
......................................................................
Disk /dev/sdd: 3907029168 sectors, 1.8 TiB
   3      2081282048      2853033983   368.0 GiB   8300  poppy-storage
   4      2853033984      3274092543   200.8 GiB   8300  poppy-encrypt
```


## Make filesystem ##

_**Warning**_: two layers, **Luks** and **Bcache**, will be used, with one filesystem, **btrfs**. This setup can quickly become a mess and the order things are to be done is important. Best practice is to let the  encrypted containers reside below stacked block devices (in our case _Btrfs_).

### 1- Bcache ###
[Bcache](http://bcache.evilpiepirate.org/) is a Linux kernel block layer cache. It allows one fast disk drive such as flash-based solid state drives (SSDs) to act as a _**caching device**_ for one or more slower hard disk drives, the _**backing devices**_. _Bcache_ migrates data from the caching device to the backing device to persist data and make room for new data in the cache

![bcache scheme](https://github.com/SlackEnlightened/enl-global/blob/master/bcache.png)

_**Note:**_
* the caching device shall be a whole device, when backing devices can be whatever partitions on any HD.
* in case of any error with a need to run again _make fs_, best is to first run ```# wipefs -a``` first on the
partitions, otherwise the kernel may accidentally misdetect filesystems that are no longer there.
* the _**backing device**_ has to be formatted as a _bcache block device_. In case of an existing formatted partition, one must try [blocks to-bcache](https://github.com/g2p/blocks#bcache-conversion).
```
 make-bcache --wipe-bcache --block 4k --bucket 2M -B /dev/sdd4 -C /dev/sdb2 --discard
```

_**Note:**_
The above command set
* a _bucket size_ of 2Mb. The bucket size should match the erase block size of the caching device with the intent of reducing write amplification. 2 Mb is a safe value for SSD
* discard since most modern SSDs work better with it
* the block size should match the backing devices sector size which will usually be either 512 or 4k
* all associated disks are partitioned at once so bcache will automatically attach "-B backing stores" to the "-C ssd cache"

Register the caching device against the backing device.
```
# echo 93d1664f-8a3a-4a0d-9616-8cf422073438 > /sys/block/bcache1/bcache/attach
```
Enable write-back mode to gain maximum performance
```
# echo writeback > /sys/block/bcache1/bcache/cache_mode
```

#### Management
To see the state of the bcache device:
```
$ ls /sys/block/sdb/sdb2/bcache
block_size  btree_written  bucket_size  cache_replacement_policy  clear_stats  discard  io_errors  metadata_written  nbuckets  priority_stats  set@  written
```
Then
```
# cat /sys/block/sdb/sdb2/bcache/...
```
### 2 - Dmcrypt + LUKS ###

**_NOTE_: unfortunately, nspawn container does not see a mapping encrypted device. It is thus impossible to mount and use an encrypted Data Base.The below settings are kept for the record.**

As of linux kernel 3.2, it is now considered safe to have _btrfs_ on top of _dmcrypt_. One must encrypt the partition before running `mkfs.btrfs`.

#### Configure LUKS partition ####
This is done with the _cryptsetup_ command. It will manage __plain dm-crypt__ and __LUKS__ encrypted volumes.
LUKS encrypted partition are usually preferred as offering less user errors.

* fill the device with random data
The below command is much faster than `dd if=/dev/random of=/dev/mapper/container`but provides lower quality random data.
```
# badblocks -c 10240 -s -w -t random /dev/vdb1
...............................................
Testing with random pattern: done                                                 
Reading and comparing: done  
```
* create a keyfile
A keyfile is any file in which the data contained within it is used as the passphrase to unlock an encrypted volume. Best practice is to put the keyfile elswhere the computer (remote, USB device...).
```
# mkdir /etc/keys
# dd if=/dev/urandom of=/etc/keys/dahlia.luks bs=4k count=1
4+0 records in
4+0 records out
2048 bytes (2.0 kB) copied, 0.000511517 s, 4.0 MB/s
```
* format partition with the keyfile
Here we are using the default AES cipher in XTS mode with an effective 256-bit encryption
```
# cryptsetup -s 512 luksFormat /dev/vdb1 /etc/keys/poppy.luks
```

* check the partition is encrypted

```
# cryptsetup luksDump /dev/vdb1
 LUKS header information for /dev/bcache0

Version:       	1
Cipher name:   	aes
Cipher mode:   	xts-plain64
```

* give a name to the partition 
```
# cryptsetup --key-file /etc/keys/dahlia.luks luksOpen /dev/vdb1  storage-encrypt
```

#### Unlock/Mapp LUKS partition ####

```
# cryptsetup open /dev/vdb1 storage-encrypt --key-file /etc/keys/dahlia.luks 
```

To access the device's decrypted contents, a mapping must be established using the kernel device-mapper. 

```
$ ls /dev/mapper
.................
storage-encrypt

```
* More commands
Remove the mapping:

```
# cryptsetup --key-file /etc/keys/dahlia.luks luksClose storage-encrypt
```

Remove key
```
# cryptsetup --key-file /etc/keys/dahlia.luks luksRemoveKey /dev/vdb1
```

### 3- Make Btrfs on Luks encrypted sdd4 ###

```
# mkfs.btrfs -L storage-encrypt /dev/mapper/storage-encrypt
$ lsblk -o NAME,KNAME,MAJ:MIN,FSTYPE,LABEL
...............................................
vdb                 vdb   252:16              
├─vdb1              vdb1  252:17  crypto_LUKS 
│ └─storage-encrypt dm-0  253:0   btrfs       storage-encrypt
```


### Make Btrfs on SSD partition sdb1 ###
```
# mkfs.btrfs -f -L poppy-root /dev/sdb1
```

**TIP**: to fill the partition:

```
# btrfs filesystem resize max /path/to/partition
```

### Create subvolume ###
```
# mkdir /mnt/btrfs
# mount -t btrfs /dev/sdb1 /mnt/btrfs
# cd /mnt/btrfs

# btrfs subvolume create var
# btrfs subvolume create etc
# btrfs subvolume create rootvol
```
Check everything is correct
```
# btrfs subvolume list .
ID 266 gen 39 top level 5 path rootvol
ID 268 gen 41 top level 5 path var
ID 269 gen 42 top level 5 path etc
```

Create subvolume for DB
```
# mount /dev/dm-7 /mnt/btrfs
# btrfs subvolume create db
```

Create subvolume for storage
```
mount /dev/sdd3 /mnt/btrfs
btrfs subvolume create storage
```

Verify the overall Btrfs filesystem:
```
# btrfs filesystem show
Label: 'poppy-root'  uuid: ef1b44cd-e7b0-4166-b933-e7d4d20a1171
	Total devices 1 FS bytes used 915.97MiB
	devid    1 size 80.00GiB used 3.01GiB path /dev/sdb1

Label: 'poppy-snapshots'  uuid: 89979a3d-d8eb-4464-a6c6-5f514d766643
	Total devices 1 FS bytes used 112.00KiB
	devid    1 size 162.74GiB used 2.04GiB path /dev/sda2

Label: 'poppy-storage'  uuid: a1e643cf-5bb3-42db-b977-8b9a105c72f7
	Total devices 1 FS bytes used 400.00KiB
	devid    1 size 368.00GiB used 2.04GiB path /dev/sdd3

Label: 'poppy-db'  uuid: de093502-cbc7-4f88-a564-eaf845953742
	Total devices 1 FS bytes used 400.00KiB
	devid    1 size 200.78GiB used 2.04GiB path /dev/bcache0
```
_**Note:**_
* even though subvolumes looks like an ordinary subdirectory (as returned by the **ls** command), the filesystem treats it as if it were on a separate physical device.
* contrary to what can be written here and there, it is a bad practice to create nested subvolumes (i.e subvol/myPartition).


## Mount option ##

### SSD
#### TRIM ###
In order to sustain long term performance, it is needed to run the __TRIM__ command. There is no need to add the `discard` mount flag as we cron _fstrim_ periodically with _systemd service_.

To verify SSD suuport TRIM, run the following command:
```
# hdparm -I /dev/sda | grep TRIM
        *    Data Set Management TRIM supported (limit 1 block)
        *    Deterministic read data after TRIM
```

#### Use of tmpfs ##
* In order to speed and save read/write cycles, one can relocate some highly used directory to a _tmpfs_ filesystem. This is achieved with [anything-sync-daemon](https://github.com/graysky2/anything-sync-daemon).
* Under systemd, `/tmp` is automatically mounted as a _tmpfs_ even though you have no entry for that in your `/etc/fstab`.

#### Disable CoW for Data Base
By default, btrfs performs CoW for all files. CoW comes with some advantages, but can negatively affect performance with large files that have small random writes because it will fragment them (even if no "copy" is ever performed!). It is recommended to disable CoW for database files.

Use the ```nodatacow``` option


## FSTAB ##

### Btrfs ###
* in /etc/fstab, the mount option _subvol="subvolume-name"_ has to be specified, and the fsck setting in the last field has to be 0.
* btrfs file systems can make use of zlib (default) and lzo compression which means that compressible files will be stored in compressed form on the hard drive which saves space. Using compression, especially **lzo** compression, can improve the throughput performance

### SSD ###
* Using the _noatime_ option fully disables writing file access times to the drive every time you read a file.
* autodefrag : will detect random writes into existing files and kick off background defragging.
* ssd : turn on some of the SSD optimized behaviour within btrfs

_**NOTE**_: _discard_ (Enables discard/TRIM on freed blocks) is not used as trim is run periodically

```
/etc/fstab
---------------------------------------------------------
LABEL=poppy-root                                 /var/lib/machines/poppy                btrfs           rw,noatime,autodefrag,compress=lzo,ssd,subvol=rootvol   0       0
LABEL=poppy-root                                 /var/lib/machines/poppy/etc            btrfs           rw,noatime,autodefrag,compress=lzo,ssd,subvol=etc       0       0
LABEL=poppy-root                                 /var/lib/machines/poppy/var            btrfs           rw,noatime,autodefrag,compress=lzo,ssd,subvol=var       0       0
LABEL=poppy-storage                              /var/lib/machines/poppy/storage        btrfs           rw,noatime,autodefrag,compress=lzo,nodatacow,subvol=storage       0       0
LABEL=poppy-db                                   /var/lib/machines/poppy/db             btrfs           rw,noatime,autodefrag,compress=lzo,subvol=db            0       0

```


## Crypttab

The ```/etc/crypttab``` (or, encrypted device table) file contains a list of encrypted devices that are to be unlocked when the system boots, similar to **fstab**. It is read _before_ fstab, so that dm-crypt containers can be unlocked before the filesystem inside is mounted.

```
/etc/crypttab
sdd4_crypt     UUID=c5514aef-28cc-4b1a-aefe-25f8ac1d128b    /etc/keys/poppy.luks
```

## Resources ##

[btrfs howtoforge](https://www.howtoforge.com/a-beginners-guide-to-btrfs)

[Marc Merlin btrfs blog](http://marc.merlins.org/perso/btrfs/)

[btrfs on LWM](https://lwn.net/Articles/579009/)

[btrfs wiki](https://btrfs.wiki.kernel.org/index.php/Main_Page)

[btrfs tips on Archwiki](https://wiki.archlinux.org/index.php/Btrfs_-_Tips_and_tricks)

[Archlinux on Btrfs - bitloom blog](http://blog.fabio.mancinelli.me/2012/12/28/Arch_Linux_on_BTRFS.html)

[Bcache Archwiki](https://wiki.archlinux.org/index.php/Bcache)

[Bcache official documentation](http://bcache.evilpiepirate.org/)

[Bcache documentation at Kernel.org](https://www.kernel.org/doc/Documentation/bcache.txt)

[pommi nethuis blog](http://pommi.nethuis.nl/ssd-caching-using-linux-and-bcache/)

[blocks to-bache github](https://github.com/g2p/blocks)
