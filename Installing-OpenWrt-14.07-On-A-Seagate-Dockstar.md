Installing OpenWrt is a tall order sometimes. This is especially true on kinda weird hardware.

## Prep

You will need:
* A tftp server
* A dockstar with a serial connection
* A computer to build the images (binary images are not provided?)

## Updating Uboot

Modern versions of openwrt require modern versions of uboot. The stock dockstar has an ancient version of uboot that will not be good enough.

This procedure replaces the original uboot with a new one. (first stage)
This is dangerous, as it as the potential to brick your dockstar. (requiring JTAG recovery)

```
CE>> printenv ethaddr
ethaddr=00:10:75:1A:10:4F
# Save this output! Particularly the MAC address of ethaddr
CE>> tftpboot 0x800000 openwrt-kirkwood-dockstar-u-boot.kwb
Using egiga0 device
TFTP from server 10.0.2.10; our IP address is 10.0.2.11
Filename 'openwrt-kirkwood-dockstar-u-boot.kwb'.
Load address: 0x800000
Loading: #################################################################
         ########################
done
Bytes transferred = 454108 (6eddc hex)

CE>> nand erase 0x0 6eddc
NAND erase: device 0 offset 0x0, size 0x6eddc
Erasing at 0x60000 -- 100% complete.
OK

CE>> nand write.e 0x800000 0x0 0x6eddc
CE>> reset
```

### Fixing The Environment

After the bootloader flash, your environment will need to be re-saved.

```
dockstar => setenv ethaddr 02:50:43:63:4f:0b
dockstar => setenv serverip 10.0.2.10
dockstar => setenv ipaddr 10.0.2.13
dockstar => saveenv
Saving Environment to NAND...
Erasing NAND...
Erasing at 0xe0000 -- 100% complete.
Writing to NAND... OK
```

## Building The Image

Binary images for dockstar-specific rootfs's are not available.

Here is how you can build it.

```
git clone git clone git://git.openwrt.org/14.07/openwrt.git openwrt-14.07
cd openwrt-14.07
wget https://downloads.openwrt.org/barrier_breaker/14.07/kirkwood/generic/config.kirkwood_generic -O .config
make menuconfig

Enable:
Target System (Marvell Kirkwood)  ---> 
Target Profile (Seagate FreeAgent Dockstar)  --->

Target Images  --->
[*] ubifs  ---> 
[*] Include kernel in root filesystem 
[*] Include DTB in root filesystem

make -j8 V=99

# The only file we end up needing is the ubifs rootfs image.
cp bin/kirkwood/openwrt-kirkwood-dockstar-rootfs.ubifs /var/lib/tftproot/
```

## Flashing The Image

With a modern uboot, it can understand filesystems, load kernels, etc.
So to flash the image, you can even format the filesystem from the bootloader directly!

```
dockstar => nand erase.part root

NAND erase.part: device 0 offset 0x200000, size 0xfe00000
Erasing at 0xffe0000 -- 100% complete.
OK

dockstar => ubi part root ; ubi remove rootfs ; ubi create rootfs
UBI: mtd1 is detached from ubi0
UBI: attaching mtd1 to ubi0
UBI: physical eraseblock size:   131072 bytes (128 KiB)
UBI: logical eraseblock size:    129024 bytes
UBI: smallest flash I/O unit:    2048
UBI: sub-page size:              512
UBI: VID header offset:          512 (aligned 512)
UBI: data offset:                2048
UBI: attached mtd1 to ubi0
UBI: MTD device name:            "mtd=3"
UBI: MTD device size:            254 MiB
UBI: number of good PEBs:        2032
UBI: number of bad PEBs:         0
UBI: max. allowed volumes:       128
UBI: wear-leveling threshold:    4096
UBI: number of internal volumes: 1
UBI: number of user volumes:     0
UBI: available PEBs:             2008
UBI: total number of reserved PEBs: 24
UBI: number of PEBs reserved for bad PEB handling: 20
UBI: max/mean erase counter: 1/1
Volume rootfs not found!
No size specified -> Using max size (259080192)
Creating dynamic volume rootfs of size 259080192

dockstar =>  tftpboot 0x800000 openwrt-kirkwood-dockstar-rootfs.ubifs
Using egiga0 device
TFTP from server 10.0.2.10; our IP address is 10.0.2.13
Filename 'openwrt-kirkwood-dockstar-rootfs.ubifs'.
Load address: 0x800000
Loading: #################################################################
.........................................
	 ###############################################
	 3.9 MiB/s
done
Bytes transferred = 7225344 (6e4000 hex)
# Note the IMAGE SIZE IN HEX!!! (6e4000)

dockstar => ubi write 0x800000 rootfs 6e4000
7225344 bytes written to volume rootfs

dockstar => reset
```

