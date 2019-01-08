### Set Up Static IP Address
1. At terminal enter `sudo nano /etc/dhcpcd.conf`
2. At the end of the file add the following **(Change the IP address according to the network configuration)**<br/>
* **Ethernet**<br/>
```
interface eth0
static ip_address=192.168.0.2/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```
* **WiFi**<br/>
```
interface wlan0
static ip_address=192.168.0.2/24
static routers=192.168.0.1
static domain_name_servers=192.168.0.1
```
**NOTE: The IP addresses listed above are for demonstration purpose only. Please use appropriate IP address.**