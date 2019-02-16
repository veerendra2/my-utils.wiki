Source Link - https://askubuntu.com/questions/767786/changing-network-interfaces-name-ubuntu-16-04

Create/Edit `/etc/udev/rules.d/70-persistent-net.rules` like below

```
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="xx:xx:xx:xx:xx:xx", ATTR{dev_id}=="0x0", ATTR{type}=="1", NAME="wlan0"
SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="xx:xx:xx:xx:xx:xx", ATTR{dev_id}=="0x0", ATTR{type}=="1", NAME="eth0"
```
NOTE: The MAC Address should be the MAC of device that you want to change.
