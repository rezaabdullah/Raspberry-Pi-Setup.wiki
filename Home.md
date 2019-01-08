# Welcome to the Raspberry-Pi-Setup wiki!

## Raspberry Pi Setup Instructions
There are two methods to setup Raspberry Pi:
1. General Setup (require Monitor, Keyboard and Mouse)
2. Headless Setup (w/o Monitor, Keyboard or Mouse)
### 1. General Setup (User-friendly)
Follow instructions from official Raspberry Pi Documentation: [Official Setup Instructions](https://www.raspberrypi.org/documentation/setup/)
### 2. Headless Setup (Monitor, Keyboard or Mouse not required)
**Following methods are verified in Windows 10**<br/>
*Complexities of the methods are in ascending order. However, Method 2 is* **PREFERRED** *due to security concern.*
#### **Method 1**
**Requirements:**
* Putty
* Ethernet Cable
* Text Editor i.e. Notepad/Atom/VS Code/Notepad++
* [Bonjour Application](https://support.apple.com/downloads/bonjour)<br/>

**Steps**
1. [Download Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)
2. Extract the image file
3. Burn image file to SD card with [Etcher](https://etcher.io/) or [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)
4. Once done, navigate to ***boot*** folder of the SD card from computer
5. Create an empty file with Notepad or similar text editor and name it ***ssh* (NO file extension i.e. file type).** *ssh file can also be downloaded from this repository.*
6. Mount SD Card on Pi
7. Connect ethernet cable to pi and laptop
8. Turn on the pi
9. Open [putty](https://www.putty.org/)<br/>
   a. Connection Type: SSH<br/>
   b. Host Name: **raspberrypi.local**
10. Login as (User Name): `pi`
11. Password: `raspberry`
12. At Terminal:<br/>
   a. Type `sudo raspi-config`<br/>
   b. Choose `5 Interfacing Options`<br/>
   c. Choose `P3 VNC`<br/>
   d. Use arrow key to enable it
13. [Install VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)
14. At Address Bar enter: `raspberrypi.local`. Use info from *10 & 11* when prompted to enter username and password.
#### **Method 2**
**Requirements:**
* Putty
* Ethernet Cable
* Text Editor i.e. Notepad/Atom/VS Code/Notepad++<br/>

**Steps**
1. Follow *1-5* from Method 1
6. Find and open ***cmdline.txt*** with text editor. The file can be found inside ***boot*** folder
7. Edit the file. Add `ip=192.168.1.200::192.168.1.1:255.255.255.0:rpi:eth0:off` at the end of the file. This will create a local network between RPi and the Computer whose the IP address will be `192.168.1.201`<br/>
   *The file can also be found here. Replace the original file with the file from this repository.*
8. Disconnect computer from the internet
9. Take out SD card from the computer and insert it into the RPi
10. Connect ethernet cable to RPi and computer
11. Turn on the RPi
12. From the computer open ***Network & Internet Settings*** in Control Panel 
13. Click on the network name next to ***Connections:***
14. Under ***Activity* select *Properties***<br/>
15. Select ***Internet Protocol Version 4 (TCP/IPv4)***
16. Select ***Properties***<br/>
17. Select ***Use the following IP address***<br/>
    a. IP address: `192.168.1.201`<br/>
    b. Subnet mask: `255.255.255.0`<br/>
    c. Default gateway: `192.168.1.1`<br/>
18. Open [putty](https://www.putty.org/)<br/>
   a. Connection Type: SSH<br/>
   b. Host Name: **192.168.1.200**
19. Hit `Enter` or click `open`
20. Follow steps *10-14* from Method 1
21. Once RPi is connected to WiFi network, remove `ip=192.168.1.200::192.168.1.1:255.255.255.0:rpi:eth0:off` from ***cmdline.txt*** i.e. restore original file
#### **Method 3**
**Requirements:**
* Internet connection
* Router/Modem
* Putty
* IP scanning software such as [**Advanced IP scanner**](https://www.advanced-ip-scanner.com/)
* Ethernet Cable (w/o WiFi)
* Text Editor i.e. Notepad/Atom/VS Code/Notepad++<br/>

**Steps**
1. Follow *1-6* from Method 1
7. Connect Pi to the router via ethernet cable
8. Turn on the pi
9. Obtain Pi's IP address from the router
10. Follow *9-14* from Method 1

#### **Method 4**
**Requirements:**
* Internet connection
* Router/Modem
* Putty
* IP scanning software such as [**Advanced IP scanner**](https://www.advanced-ip-scanner.com/)
* Text Editor i.e. Notepad/Atom/VS Code/Notepad++
* [Bonjour Application](https://support.apple.com/downloads/bonjour)<br/>

**Steps**
1. Follow *1-6* from Method 1
2. Download `wpa_supplicant.conf` from the repo
3. Enter SSID (Wifi Network Name) and Password
9. Turn on the pi
10. Use IP scanning software to identify Raspberry Pi IP address
11. Obtain Pi's IP address from the router
12. Follow *9-14* from Method 1