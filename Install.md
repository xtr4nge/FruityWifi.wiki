### Kali Linux Version
FruityWifi is now part of Kali Linux repositories.
- `apt-get install fruitywifi`
- `/etc/init.d/fruitywifi start`
- `/etc/init.d/php5-fpm start`

Go to **http://localhost:8000** (for http) <br>
Go to **https://localhost:8443** (for https) 

user: admin<br>
pass: admin
<br><br>
Note: installing `fruitywifi` will install all modules. If you want to install only some modules, you can install  `fruitywifi-core` first and then each module, for example `fruitywifi-module-dnsspoof`. 
<br><br>


### x86/x64 Version

script: [install-FruityWifi.sh](https://github.com/xtr4nge/FruityWifi/blob/master/install-FruityWifi.sh)
<br>**Note**: you need to download the master.zip file.

- You need Debian (or based) installed (or a Live CD version) to use this script.
- Download the zip file from https://github.com/xtr4nge/FruityWifi/archive/master.zip
- Unzip the file and run **install-FruityWifi.sh** (This script will install all the dependencies and setups)
- Done. 

Go to **http://localhost:8000** (for http) <br>
Go to **https://localhost:8443** (for https) 

user: admin<br>
pass: admin
<br><br>


### ARM version (Raspberry Pi)

script: [install-FruityWifi.sh](https://github.com/xtr4nge/FruityWifi/blob/master/install-FruityWifi.sh)
<br>**Note**: you need to download the master.zip file.

- You need a Raspbian, Pwnpi or Kali Linux version to use this script.
- Download the zip file from https://github.com/xtr4nge/FruityWifi/archive/master.zip
- Unzip the file and run **install-FruityWifi.sh** (This script will install all the dependencies and setups)
- Done. 

Go to **http://localhost:8000** (for http) <br>
Go to **https://localhost:8443** (for https) 

user: admin<br>
pass: admin
<br><br>


### SD image for Raspberry Pi (Pwnpi version) [FruityWifi v1.9]
**Note**: This image contains a very old FruityWifi version. We recommend to upgrade to the latest FruityWifi version.


Link: [FruityWifi-1.9-SD-pwnpi](https://mega.co.nz/#!msQBkDoY!520U9XWEbtCou8NWkY7X87ADS1wlcboL4KWwuRost9c)
<br>

sha1sum: 08b725f9e7da94345aa9d9f25ad869457631e441  FruityWifi-1.9-SD-pwnpi.img.7z

How to: http://docs.kali.org/armel-armhf/install-kali-linux-arm-raspberry-pi <br>

**IMPORTANT**: replace origin and destination path with your details <br>
Example: `dd if=FruityWifi-1.9-SD-pwnpi.img of=/dev/mmcblk0 bs=512`<br>

root: **toor** (user:pass)
<br><br>
http://localhost:8000 (HTTP) <br>
https://localhost:8443 (HTTPS)
<br><br>
user: admin <br>
pass: admin
<br><br>


### SD image for Raspberry Pi (Raspbian version) [FruityWifi v1.7] 
**Note**: This image contains a very old FruityWifi version. We recommend to upgrade to the latest FruityWifi version.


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
