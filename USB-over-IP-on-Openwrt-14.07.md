
## Reference
http://wiki.openwrt.org/doc/howto/usb.iptunnel


## Install
```
#Force Install
opkg update
opkg install kmod-usb-ohci
opkg install http://downloads.openwrt.org/attitude_adjustment/12.09/kirkwood/generic/packages/glib2_2.26.1-3_kirkwood.ipk

opkg install --force-depends http://downloads.openwrt.org/attitude_adjustment/12.09/kirkwood/generic/packages/usbip_1.1.1-2_kirkwood.ipk
opkg install --force-depends http://downloads.openwrt.org/attitude_adjustment/12.09/kirkwood/generic/packages/usbip_1.1.1-2_kirkwood.ipk

opkg install --force-depends http://downloads.openwrt.org/attitude_adjustment/12.09/kirkwood/generic/packages/usbip-client_1.1.1-2_kirkwood.ipk
opkg install --force-depends http://downloads.openwrt.org/attitude_adjustment/12.09/kirkwood/generic/packages/usbip-client_1.1.1-2_kirkwood.ipk

opkg install --force-depends http://downloads.openwrt.org/attitude_adjustment/12.09/kirkwood/generic/packages/usbip-server_1.1.1-2_kirkwood.ipk
opkg install --force-depends http://downloads.openwrt.org/attitude_adjustment/12.09/kirkwood/generic/packages/usbip-server_1.1.1-2_kirkwood.ipk

modprobe usbip-core
modprobe usbip-host
```

## Configure

```
usbipd -D
usbip list -l
usbip bind -b 1-1.4.3
```

## Check on the remote side that they are there

```
/usr/lib/linux-tools/`uname -r`/usbip list -r $remote_host
```
