### x86/x64 Version

script: [install-FruityWifi.sh](https://github.com/xtr4nge/FruityWifi/blob/master/install-FruityWifi.sh)
<br>**Note**: you need to download the master.zip file.

- You need a Debian (or based) installed (or a Live CD version) to use this script.
- Download the zip file from https://github.com/xtr4nge/FruityWifi/archive/master.zip
- Unzip the file and run **install-FruityWifi.sh** (This script will install all the dependencies and setups)
- Done. 

Go to **http://localhost/FruityWifi** (I recommend to setup https) 

user: admin<br>
pass: admin


### ARM version (Raspberry Pi)

script: [install-FruityWifi.sh](https://github.com/xtr4nge/FruityWifi/blob/master/install-FruityWifi.sh)
<br>**Note**: you need to download the master.zip file.

- You need a Raspbian, Pwnpi or Kali Linux version to use this script.
- Download the zip file from https://github.com/xtr4nge/FruityWifi/archive/master.zip
- Unzip the file and run **install-FruityWifi.sh** (This script will install all the dependencies and setups)
- Done. 

Go to **http://localhost/FruityWifi** (I recommend to setup https) 

user: admin<br>
pass: admin


### SD image for Raspberry Pi (Pwnpi version) [FruityWifi v1.6]

Link: [FruityWifi-1.6-SD-Pwnpi-3.0](https://mega.co.nz/#!b4hikC6C!boPG5ARio4iaFU8C408-2Aok139JrVuovC2H5skE0x8)
<br>

sha1sum: 6b13c6fc67b4c29f30b92cbbfbdac13c4a1f9af2  FruityWifi-1.6-SD-Pwnpi-3.0.img.7z

How to: http://docs.kali.org/armel-armhf/install-kali-linux-arm-raspberry-pi <br>

**IMPORTANT**: replace origin and destination path with your details <br>
Example: `dd if=FruityWifi-1.6-SD-pwnpi-3.0.img of=/dev/mmcblk0 bs=1M`<br>

root: **toor** (user:pass)
<br><br>
http://localhost:8000 (HTTP) <br>
https://localhost:8443 (HTTPS)
<br><br>
user: admin <br>
pass: admin
<br><br>


### SD image for Raspberry Pi (Raspbian version) [FruityWifi v1.7]

Link: [FruityWifi-1.7-SD-Raspbian](https://mega.co.nz/#!WxBjBKIS!FDocKTxYw-XXNgQIPcVmZmJhfoJz3qSFw6EMjWlPgr4)
<br>

sha1sum: abbeaf45e0a8ce4873621f1e5fc7f0309ef9219b  FruityWifi-1.7-SD-raspbian.7z

How to: http://docs.kali.org/armel-armhf/install-kali-linux-arm-raspberry-pi <br>

**IMPORTANT**: replace origin and destination path with your details <br>
Example: `dd if=FruityWifi-1.7-SD-raspbian.img of=/dev/mmcblk0 bs=512`<br>

pi: **raspberry** (user:pass)
<br><br>
http://localhost:8000 (HTTP) <br>
https://localhost:8443 (HTTPS)
<br><br>
user: admin <br>
pass: admin
<br><br>
