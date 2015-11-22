# Linux Kernel #
The kernel is loaded on the host computer. With _systemd-nspawn_ container, resources are shared and thus the Kernel.

Host machine kernel follows recent changes and is updated regularly. The Kernel is build from source with a custom config file. This file is available in the github.

## Kernel configuration ##
### Security options ###
* _AppArmor_ support is enabled and the default security module
* restrict unprivileged access to the Kernel syslog is enable
* quotas are enable

_**Tip:**_ to see kernel settings, use the zcat command. 

Example: ensure loop devices are enabled:
```
$ zcat /proc/config.gz | grep CONFIG_BLK_DEV_LOOP
1122:CONFIG_BLK_DEV_LOOP=m
1123:CONFIG_BLK_DEV_LOOP_MIN_COUNT=0
```

### Device Drivers ###
#### Multiple devices driver support (RAID and LVM) ####
* RAID support is disabled
* Block device as cache (__Bcache__) is enabled and compiled
* Crypt, Snapshot, Thin provisioning, Cache, Mirror target are enabled

### Enable the block layer ###
#### IO Schedulers ####
* __Deadline__ and __CFQ__ I/O scedulers are enabled. Default to CFQ

## Netfilter ##

[Netfilter](http://www.netfilter.org/) is a collection of softwares which enable packet filtering, network address [and port] translation (NA[P]T) and other packet mangling. It is the re-designed and heavily improved successor of the previous Linux 2.2.x ipchains 

### Iptables ###
[iptables](https://wiki.archlinux.org/index.php/Iptables) is a command line utility for configuring Linux kernel firewall implemented within the Netfilter project.

_**NOTE**_:iptable has to be build into the kernel and not as modules to work with systemd container.

Networking >> Networking options >> Network packet filtering (replaces ipchains) >> Core Netfilter Configuration >> Netfilter Xtables support (required for ip_tables) and select the all following options as modules.

Networking >> Networking options >> Network packet filtering (replaces ipchains) >> IP: Net Filter configurationS >> IP Tables support

### Nftables ###
[Nftables](https://wiki.archlinux.org/index.php/Nftables) is a netfilter project that aims to replace the existing ip-, ip6-, arp-, and ebtables framework. It is built in the kernel.

## CFQ scheduler ##
* The __CFQ__ scheduler is preferable for HD. It provides a fair allocation of the disk
I/O bandwidth. It is the default when compiling the kernel
* The __Deadline__ scheduler is the recommended one for SSD drive. As the kernel is compiled with default CFQ scheduler, write an _udev_ rule to apply _deadline_ to SSD.

```
/etc/udev/rules.d/60-schedulers.rules
.....................................
ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="0", ATTR{queue/scheduler}="deadline"
```
 Check the scheduler when running this command:
```
$ cat /sys/block/sdb/queue/scheduler
noop [deadline] cfq
```

## Mkinitcpio ##

mkinitcpio is the next generation of initramfs creation._The initial ramdisk is in essence a very small environment (early userspace) which loads various kernel modules and sets up necessary things before handing over control to init._

The primary configuration file for mkinitcpio is ```/etc/mkinitcpio.conf``` . By default, the mkinitcpio script generates two images after kernel installation or upgrades: ```/boot/initramfs-linux.img``` and ```/boot/initramfs-linux-fallback.img```.

To generate a new image, run ```# mkinitcpio -p linux``` or ```# mkinitcpio -c /etc/mkinitcpio-custom.conf -g /boot/linux-custom.img``` in case of a custom kernel.

### Hooks

Hooks are scripts that execute in the initial ramdisk.List available hooks:
```
% mkinitcpio -L
==> Available hooks
autodetect	filesystems	mdadm_udev	sata¹		sleep		vboxhost
base		fsck		memdisk		scsi¹		strip		virtio¹
bcache		fw¹		mmc¹		sd-encrypt	systemd
block		keyboard	modconf		sd-lvm2		udev
btrfs		keymap		pata¹		sd-shutdown	usb¹
consolefont	lvm2		pcmcia		sd-vconsole	usbinput²
encrypt		mdadm		resume		shutdown	usr
```




## Ressources ##

[Mkinitcpio Archwiki](https://wiki.archlinux.org/index.php/Mkinitcpio)