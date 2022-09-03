```
sudo apt update
sudo apt upgrade
sudo apt install mariadb-server

mysql

sudo mysql_secure_installation


```


neuer User
```
CREATE USER 'caravanpi'@'localhost' IDENTIFIED BY 'caravanpi';
GRANT ALL PRIVILEGES ON CaravanPiValues.* TO 'caravanpi'@'localhost';
FLUSH PRIVILEGES;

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