### x86/x64 Version

script: [install-FruityWifi.sh](https://github.com/xtr4nge/FruityWifi/blob/master/install-FruityWifi.sh)

- You need Kali Linux installed or a Live CD version to use this script.
- Download the zip file from https://github.com/xtr4nge/FruityWifi/archive/master.zip
- Unzip the file and run **install-FruityWifi.sh** (This script will install all the dependencies and setups)
- Done. 

Go to **http://localhost/FruityWifi** (I recommend to setup https) 

user: admin<br>
pass: admin


### ARM version (Raspberry Pi)

script: [install-FruityWifi-rpi.sh](https://github.com/xtr4nge/FruityWifi/blob/master/install-FruityWifi-rpi.sh)

- You need a Raspbian or Kali Linux version to use this script.
- Download the zip file from https://github.com/xtr4nge/FruityWifi/archive/master.zip
- Unzip the file and run **install-FruityWifi-rpi.sh** (This script will install all the dependencies and setups)
- Done. 

Go to **http://localhost/FruityWifi** (I recommend to setup https) 

user: admin<br>
pass: admin


### SD image for Raspberry Pi (Raspbian version) [FruityWifi v1.0]

Link1: [FruityWifi-1.0-SD-Raspbian](http://www.filedropper.com/fruitywifi-10-sd-raspbiantar)<br>
Link2: [FruityWifi-1.0-SD-Raspbian](https://mega.co.nz/#!HE4CRLwK!F-d_QUBoTOO3Wcbq1T1FeRaPKhQkutOgpKVpE8UTkUI)<br>

sha1sum: 863e60ed821093106a6bdd7c04b03fd91263a069  FruityWifi-1.0-SD-Raspbian.tar.gz

How to: http://docs.kali.org/armel-armhf/install-kali-linux-arm-raspberry-pi <br>

**IMPORTANT**: replace origin and destination path with your details <br>
Example: `dd if=FruityWifi-1.0-SD-Raspbian.img of=/dev/mmcblk0 bs=512k`

root: **FruityWifi**

http://localhost:8000 (HTTP) <br>
https://localhost:8443 (HTTPS)

user: admin <br>
pass: admin
<br><br>

**Note**: Minor fix for FruityWifi-1.0-SD-Raspbian.tar.gz

Edit **_/etc/network/interfaces_** and add the following line:

`allow-hotplug eth0`

comment or delete the following lines:

` # allow-hotplug wlan0`<br>
` # iface wlan0 inet manual`<br>
` # wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf`<br>
` # iface default inet dhcp`<br>

exec: `apt-get remove ifplugd` <br>
exec: `update-rc.d -f squid3 remove`


### SD image for Raspberry Pi (Pwnpi version) [FruityWifi v1.6]

Link: [FruityWifi-1.6-SD-pwnpi-3.0](https://mega.co.nz/#!m4giFayZ!PoGx7WcOAg0Iw5tqIXgDDR87AtY74qFfY5K-MGpp_ZQ)<br>

sha1sum: 3c59109674813367478416f58d8fe0fcd6b7ff72  FruityWifi-1.6-SD-pwnpi-3.0.img.7z

How to: http://docs.kali.org/armel-armhf/install-kali-linux-arm-raspberry-pi <br>

**IMPORTANT**: replace origin and destination path with your details <br>
Example: `dd if=FruityWifi-1.0-SD-Raspbian.img of=/dev/mmcblk0 bs=512k`<br>

**Note**: after copy the image in the SD card, exec `e2fsck -f /dev/mmcblk0p2`

root: **FruityWifi**
<br><br>
Start Apache2: `/etc/init.d/apache2 start`
<br><br>
https://localhost:8443 (HTTPS)

user: admin <br>
pass: admin
<br><br>
