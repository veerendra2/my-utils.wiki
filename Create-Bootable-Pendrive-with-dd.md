1. Unmount the Pendrive
```
$ lsblk # Identify the pendrive disk name
$ sudo umount /dev/sd<?><?>  
```
Copy bytes to Pendrive from `.iso`
```
$ sudo dd bs=4M if=path/to/input.iso of=/dev/sd<?> conv=fdatasync  status=progress
```
Source: https://askubuntu.com/questions/372607/how-to-create-a-bootable-ubuntu-usb-flash-drive-from-terminal