### Set up Serial Port (***Swap serial ports***)
Raspberry Pi 3 has two serial ports, named `ttyS0` and `ttyAMA0`. By default, `ttyAMA0` is mapped for Bluetooth while `ttyS0` is reserved for hardware GPIO. Since `ttyAMA0` has higher performance and more reliable compared to `ttyS0`, it is necessary to swap the ports. The steps to swap the ports are listed below:
1. Edit **config.txt:** At terminal enter `sudo nano /boot/config.txt`
2. At the last line add `enable_uart=1` and save the file
3. Stop **Getty(console)** Service: At terminal enter `sudo systemctl stop serial-getty@ttyS0.service`
4. Disable **Getty(console)** Service: At terminal enter `sudo systemctl disbale serial-getty@ttyS0.service`
5. Edit **cmdline.txt:** At terminal enter `sudo nano /boot/cmdline.txt`
6. Remove `console=serial0,115200` and save the file
7. Reboot RPi to take effect
8. Reedit **config.txt:** At terminal enter `sudo nano /boot/config.txt`
9. To point Bluetooth to `ttyS0` add `dtoverlay=pi3-miniuart-bt` or to disable Bluetooth add `pi3-disable-bt` at the end of the file
10. Reboot RPi
11. At terminal enter `ls -l /dev` : `serial0` should point to `ttyAMA0` while `serial1` should point to `ttyS0`