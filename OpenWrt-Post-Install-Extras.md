This assumes you have a decent amount of space.

```
rm /etc/banner

opkg update

opkg install vim-full procps-ng-ps procps-ng-top

opkg install bash
sed -i 's/ash/bash/' /etc/inittab
sed -i 's/ash/bash/' /etc/passwd

# Block and usb storage stuff
opkg install lsblk cryptsetup kmod-crypto-ecb kmod-crypto-xts kmod-crypto-iv kmod-crypto-misc kmod-crypto-user cryptsetup kmod-fs-ext4 e2fsprogs
```