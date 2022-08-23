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

neue Datenbank für den CaravanPi generieren

```
sudo mysql -uroot -p
CREATE DATABASE CaravanPiValues;
```


Erzeugen der Tabellen für den CaravanPi
```
create table temperaturen (sensor_id VARCHAR(20) NOT NULL PRIMARY KEY, zeitstempel TIMESTAMP NOT NULL, temperatur FLOAT(10,2) NOT NULL);

create table klimawerte (sensor_id VARCHAR(20) NOT NULL PRIMARY KEY, zeitstempel TIMESTAMP NOT NULL, temperatur FLOAT(10,2) NOT NULL, luftdruck FLOAT(10,2) NOT NULL, luftfeuchtigkeit FLOAT(10,2) NOT NULL);

create table gasfuellgrad (sensor_id VARCHAR(20) NOT NULL PRIMARY KEY, zeitstempel TIMESTAMP NOT NULL, gewicht FLOAT(10,0) NOT NULL, fuellgrad FLOAT(10,0) NOT NULL);

create table ausrichtung (zeitstempel TIMESTAMP NOT NULL PRIMARY KEY, aktuell_x FLOAT NOT NULL, aktuell_y FLOAT NOT NULL, aktuell_z FLOAT NOT NULL, toleranz_x FLOAT NOT NULL, toleranz_y FLOAT NOT NULL, letztes_x FLOAT, vorletztes_x FLOAT, differenz_hinten_links INT NOT NULL, differenz_hinten_rechts INT NOT NULL, differenz_vorne_links INT NOT NULL, differenz_vorne_rechts INT NOT NULL, differenz_zentral_links INT NOT NULL, differenz_zentral_rechts INT NOT NULL, differenz_deichsel INT NOT NULL);

create table tankfuellgrad (tank_id VARCHAR(20) NOT NULL PRIMARY KEY, zeitstempel TIMESTAMP NOT NULL, fuellgrad FLOAT(10,0) NOT NULL);

create table spannung (quellen_id VARCHAR(20) NOT NULL PRIMARY KEY, zeitstempel TIMESTAMP NOT NULL, spannung FLOAT(15,3) NOT NULL);




create table defaults_CaravanPi (schreibe_datenbank BOOLEAN NOT NULL, schreibe_dateien BOOLEAN NOT NULL, anzahl_waagen INT UNSIGNED NOT NULL, anzahl_tanks INT UNSIGNED NOT NULL);

create table defaults_ausrichtung ();

create table defaults_abmessungen ();

create table defaults_gaswaagen ();

create table defaults_tanks ();

create table defaults_spannung ();

```

