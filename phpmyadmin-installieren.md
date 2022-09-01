gemäß https://pimylifeup.com/raspberry-pi-phpmyadmin/

```
sudo apt install phpmyadmin
```

während der Installation den Webserver apache auswählen durch <Leertaste> + <return>

Da unsere Datenbank bereits installiert und konfiguriert ist, die Frage ob die Datenbank via phpmyadmin/dbconfig-common  konfiguriert werden soll mit <Nein> beantworten (mit Cursor zu <Nein> bewegen und <Enter> drücken)

##Apache vorbereiten
Konfiguration anpassen
```
sudo nano /etc/apache2/apache2.conf
```
am Ende einfügen
```
# phpmyadmin aktivieren
Include /etc/phpmyadmin/apache.conf
```

Restart Apache
```
sudo service apache2 restart
```

phpmyadmin aufrufen
http://192.168.178.139/phpmyadmin

User: caravanpi
Passwort: <das von Ihnen für den MariaDB User caravanpi vergebene Passwort>