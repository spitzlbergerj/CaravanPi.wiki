gemäß https://raspberrytips.com/install-mariadb-raspberry-pi/

Raspberry OS auf aktuellen Stand bringen
```
sudo apt update
sudo apt upgrade
```

MariaDB installieren
```
sudo apt install mariadb-server
```

MariaDB und root User sicher machen
```
sudo mysql_secure_installation
```

neuen User anlegen
```
CREATE USER 'caravanpi'@'localhost' IDENTIFIED BY 'caravanpi';


```

Setzen eines Passworts für den User root bzw für einen anderen User 
```
sudo mysql -uroot -p mysql
SET PASSWORD = PASSWORD('diesisteingeheimespasswort');

SET PASSWORD FOR 'caravanpi'@'localhost' = PASSWORD('diesisteinsehrgeheimespasswort');
```

Einloggen als User caravanpi in die Datenbank CaravanPiValues
```
sudo mysql -ucaravanpi -p CaravanPiValues
```

Nützliche Kommandos zur Administration von Datenbanken und Tabellen
```
SHOW DATABASES;
use <datenbank_name>;

SHOW TABLES FROM <datenbank_name>;
SHOW TABLES;

SHOW FIELDS FROM <tabellen_name> FROM <datenbank_name>;
SHOW COLUMNS FROM <datenbank_name>.<tabellen_name>;
```