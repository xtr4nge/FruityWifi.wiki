### Login


![Login](http://imageshack.us/a/img94/800/4wcu.png)

url: **http://localhost/FruityWifi/**<br>
user: **admin**<br>
pass: **admin**

### Status

![Status](http://imageshack.us/a/img690/1729/hg0j.png)

**Services**
- Wireless: Start|Stop wireless access point. (hostapd)<br>
- Supplicant: Connects to the internet using a wireless interface
- Karma: REF: http://www.digininja.org/karma/
- URL Snarf: Start|Stop urlsnarf
- DNS Spoof: Start|Stop dnsspoof
- Kismet: Start|Stop kismet
- Squid: Start|Stop squid3
- sslstrip: Start|Stop sslstrip

**Interfaces/IP**
List of interfaces and IPs assigned

**Stations**
List of hosts connected

**DHCP**
List of IPs assigned to the connected hosts

### Config

![Config](http://imageshack.us/a/img842/3041/anqb.png)

**Interfaces**
- Internet: Use these interfaces to connect to the internet (eth|wlan)
- Wifi: Use these interfaces as access point (hostapd|karma)
- Extra: Use these interfaces for extra features like Kismet
- Supplicant: Use this interface to connect internet through wireless. **Note**: use a different interface as for Wifi interface

**Wireless Setup**
- Open | Secure: Select an Open or Secure access point. (Secure access point requires a passphrase) 
- Change SSID: Change the SSID name
- passphrase: Passphrase for the Secure access point option

**WPA Supplicant**
- supplicant_ssid: SSID of the access point to connect through wireless (internet)
- supplicant_psk: pass of the access point to connect through wireless (internet)

**DNS Spoof Config**
- configuration file for dnsspoof

**Password**
- change the admin password

### Modules

![Modules](http://imageshack.us/a/img547/7776/iy89.png)

List of modules (Start|Stop|Edit|View)

### Logs

Log files for URLSNARF, URLSPOOF, DNSMASQ

### Logout

Logout admin session