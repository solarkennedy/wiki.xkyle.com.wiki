This assumes you have a decent amount of space.

```
rm /etc/banner

# Enable more packages
sed -i '/^#.*barrier_breaker_packages.* /s/^#//' /etc/opkg.conf
sed -i '/^#.*barrier_breaker_oldpackages.* /s/^#//' /etc/opkg.conf

opkg update

opkg install vim-full

opkg install bash bash-completion
sed -i 's/ash/bash/' /etc/inittab
sed -i 's/ash/bash/' /etc/passwd

opkg install procps-ps
```