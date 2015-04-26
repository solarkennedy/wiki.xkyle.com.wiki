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
u-boot>> printenv 
##
Save this output! Particularly the MAC address of ethaddr
##
u-boot>> tftpboot 0x800000 openwrt-kirkwood-dockstar-u-boot.kwb
Using egiga0 device
TFTP from server 10.0.2.10; our IP address is 10.0.2.11
Filename 'openwrt-kirkwood-dockstar-u-boot.kwb'.
Load address: 0x800000
Loading: #################################################################
         ########################
done
Bytes transferred = 454108 (6eddc hex)

u-boot>> nand erase 0x0 6eddc
NAND erase: device 0 offset 0x0, size 0x6eddc
Erasing at 0x60000 -- 100% complete.
OK

u-boot>> nand write.e 0x800000 0x0 0x6eddc
u-boot>> reset
```

### Fixing The Environment

After the bootloader flash, your environment will need to be re-saved.

```
dockstar => set ethaddr 02:50:43:63:4f:0b
dockstar => saveenv
Saving Environment to NAND...
Erasing NAND...
Erasing at 0xe0000 -- 100% complete.
Writing to NAND... OK
dockstar => reset
```

## Building The Image

...

## Flashing The Image

