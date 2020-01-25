0. Disable secure boot in UEFI
1. Install Virtual Box
```
sudo apt-get install virtualbox
```
2. Generate Keys
  ```
  openssl req -new -x509 -newkey rsa:2048 -keyout vboxdrv.priv -outform DER -out vboxdrv.der -nodes -days 36500   -subj "/CN=MySelf/"
  ```
3. Sign `vboxdrv` module
  ```
  sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 ./vboxdrv.priv ./vboxdrv.der $(modinfo -n     vboxdrv)
  ```
4. Import keys to enroll
  ```
  sudo mokutil --import vboxdrv.der
  ```
  * It will ask for password. This is the password you need to enter to confirm enroll during next reboot
5. Reboot
  * During booting, UEFI prompt for enrollment, navigate to menu and confirm the enrollment of keys with password 