Install Apache Web Server:

````
sudo apt-get update
sudo apt-get install apache2
````

Activating CGI Enhancements
````
sudo a2enmod cgid
````

Add HTML directory Caravan Pi incl. CGI extension
````
sudo cp ~/CaravanPi/html/apache-conf/000-default.conf /etc/apache2/sites-enabled
````

Restart Apache Server
````
sudo /etc/init.d/apache2 restart
````

Allow Apache users to use GPIO.
````
sudo usermod -a -G gpio www-data
````

Install PHP
````
sudo apt install php php-mbstring
````

see also https://howtoraspberrypi.com/how-to-install-web-server-raspberry-pi-lamp

