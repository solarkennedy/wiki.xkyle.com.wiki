## Assumptions

* Already downloaded images ready for tftp. (ubifs, zimage)
* Already upgraded uboot to 2014.04

## Procedure

Erase stuff:
```
nand erase 0x200000 0xfe00000
ubi part root
ubi create rootfs 0xA00000
tftpboot 0x800000 openwrt-15.05-kirkwood-dockstar-rootfs.ubifs
ubi write 0x800000 rootfs 44e800
ubi create rootfs_data
```

Fix up boot args:
```
setenv bootcmd 'setenv bootargs ${console} ${mtdparts} ${bootargs_root}; ubi part root; ubifsmount ubi:rootfs; run ubiboot_n1'
setenv ubiboot_n1 'ubifsload 0x800000 ${kernel}; ubifsumount; bootz 0x800000'
saveenv
```

Do a first boot from tftp:
```
setenv bootargs ${console} ${mtdparts} ${bootargs_root}
tftpboot 0x800000 openwrt-15.05-kirkwood-dockstar-zImage
bootz 0x800000;
```

Inside the first boot, save the kernel and dtb:
```
mkdir -p /rom/boot
opkg update && opkg install openssl-util
wget -O /rom/boot/dockstar.dtb http://downloads.openwrt.org/chaos_calmer/15.05/kirkwood/generic/openwrt-15.05-kirkwood-dockstar.dtb
wget -O /rom/boot/zImage       http://downloads.openwrt.org/chaos_calmer/15.05/kirkwood/generic/openwrt-15.05-kirkwood-dockstar-zImage
reboot
```

On the reboot after that it should boot without manual intervention.
