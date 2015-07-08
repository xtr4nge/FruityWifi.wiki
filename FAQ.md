**I can't login to FruitWifi web interface and I see weird characters on the page like "?>"**
<br>Enable PHP short_open_tag on php.ini file
<br>
<br>
**I can't do anything and I can't save the setup using the config page (web interface)**
<br>This is a privileges problem. FruityWifi uses sudo to execute commands.
Verify that the file /etc/sudoers.d/fruitywifi exists with privileges [owner:root, group:root]
<br>
<br>
**I can't enable wireless from the status page (web interface)**
<br>Check the setup on the config page. In [AP] mode, select Hostapd if your wireless card is supported otherwise use Airmon-ng mode. Realtek and other chipsets are not supported by Hostapd, so Airmon-ng needs to be used. Mana and Karma are only supported by Hostapd modes.
<br>
<br>
**Wireless gets enabled but looks like DHCP it is not working**
<br>We saw this behaviour with wireless cards not supported by Hostapd, please try with Airmon-ng mode.
<br>
<br>
**I can't enable some modules.**
<br>There are some modules that require other modules or services to be enabled first, such us Mana that requires [Hostapd-Mana] Wireless being enabled before.
<br>
<br>
**I can't install one of the modules|plugins.**
<br>Verify that all the dependecies are installed accessing the module page using the web interface.
<br>
<br>
**Still... I can't install one of the modules|plugins.**
<br>Try to run the installation script manually. Each module|plugin contains an
installation script. Go to the folder /usr/share/fruitywifi/www/modules/{module-name}/includes/ and
execute manually the script install.sh. You will see on the screen output what the problem is.
<br>
<br>
**Other**
<br>You can always submit the issues and problems on Github. We will help you as soon as possible and it will help us to identify and fix bugs. :: [issues page](https://github.com/xtr4nge/FruityWifi/issues)