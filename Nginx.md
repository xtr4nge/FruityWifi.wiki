## Nginx + PHP-FPM

<font style="font-family: courier">
**In case that you need to re-install/setup Nginx, please follow these steps:**

### SETUP
apt-get -y install nginx php5-fpm
</font>
<br>mkdir /etc/nginx/ssl
<br>openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out  /etc/nginx/ssl/nginx.crt

<br>rm /etc/nginx/sites-enabled/default

cd /etc/nginx/sites-enabled/
<br>wget https://raw.githubusercontent.com/xtr4nge/FruityWifi/master/nginx-setup/FruityWifi

cd /etc/php5/fpm/pool.d/
<br>wget https://raw.githubusercontent.com/xtr4nge/FruityWifi/master/nginx-setup/fpm/443.conf
<br>wget https://raw.githubusercontent.com/xtr4nge/FruityWifi/master/nginx-setup/fpm/80.conf
<br>wget https://raw.githubusercontent.com/xtr4nge/FruityWifi/master/nginx-setup/fpm/8000.conf
<br>wget https://raw.githubusercontent.com/xtr4nge/FruityWifi/master/nginx-setup/fpm/8443.conf

echo "." >> /var/www/index.php

<br>/etc/init.d/apache2 stop
<br>/etc/init.d/nginx restart
<br>/etc/init.d/php5-fpm restart

<br>update-rc.d -f apache2 remove
<br>update-rc.d nginx defaults

### CHECK
http://localhost:8000 [FruityWifi HTTP]
<br>https://localhost:8443 [FruityWifi HTTPS]

<br>http://localhost [HTTP]
<br>https://localhost [HTTPS]

**You can also try checking the open ports:**
nmap -p 80,443,8000,8443 localhost
<br>or
<br>netstat -anp|grep -iEe "(:80 |:443 |:8000 |:8443 ).+ LISTEN"
