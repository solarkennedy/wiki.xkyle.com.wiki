First, on Bluez5 sdp is [broken](https://bbs.archlinux.org/viewtopic.php?id=201672) so fix that first.

Then look to see if there are serial ports being advertised

    sdptool browse local 

No? Then add a channel for serial ports

    sdptool add --channel=1 SP

Then you can serve a tty:

    rfcomm watch -r /dev/rfcomm0  /sbin/agetty rfcomm0 115200 linux --autologin root