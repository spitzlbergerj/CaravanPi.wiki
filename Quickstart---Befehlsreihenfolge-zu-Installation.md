## Hinweis 

_Diese Übersicht befindet sich gerade im Aufbau und ist noch nicht vollständig!_

Bitte nutzen Sie diese Befehlsreihenfolge lediglich als Referenz. Arbeiten Sie beim Neuaufbau eines CaravanPis die einzelnen Kapitel nacheinander durch. Sie enthalten wichtige Hinweise zur Verkabelung, zum Testen der Aufbauten usw., die in dieser Übersicht NCIHT enthalten sind.

## Raspberry Pi
* Verwenden Sie mindestens einen Raspberry Pi 3 B+

## Grundsätzliche Installation Raspberry Pi

* Erstellen einer SD Karte mit **Raspberry Pi Imager**
   * Betriebssystem --> Raspberry Pi OS (other) --> Raspberry Pi OS (64-bit)
   * Zahnradsymbol
      * Hostname: "CaravanPi"
      * SSH aktivieren --> Password verwenden
      * Benutzername und Passwort setzen --> Benutzer "pi"
      * Wifi einrichten --> SSID und Passwort eintragen
      * Spracheinstellungen festlegen
         * Zeitzone: Europe/Berlin
         * Tastaturlayout: de
* SD Karte in den Raspberry Pi einlegen, Raspberry mit Strom versorgen
* per SSH auf dem Raspberry Pi einloggen, verwenden Sie hierzu z.B. **Bitvise SSH Client** auf einem Windowsrechner
* Führen Sie `sudo raspi-config` aus
   * ...
   * ...
* Starten Sie den Raspberry Pi neu, z.B. mit `sudo reboot`

## MagicMirror installieren
* `bash -c  "$(curl -sL https://raw.githubusercontent.com/sdetweil/MagicMirror_scripts/master/raspberry.sh)"`
   * pm2 für automatischen Start verwenden
   * Screen saver abschalten

## CaravanPi Skripte installieren
```
cd ~
git clone https://github.com/spitzlbergerj/CaravanPi
```

## MagicMirror vorbereiten
```
cd ~/MagicMirror
npm install async
```


```
cd modules
git clone https://github.com/Jopyth/MMM-Remote-Control.git
cd MMM-Remote-Control
npm install
```


* ```nano ~/MagicMirror/config/config.js``` 
   * vor dem Modul clock einfügen
     ```
     {  
         module: 'MMM-Remote-Control',
         // uncomment the following line to show the URL of the remote control on the mirror
         // position: 'top_bar'
     },
     ```
   * vorhandene Zeilen wie folgt ändern, dabei ihre IP-Adress-Range angeben anstatt von 192.168.178 und xx, xy, xz durch spezifische Adressen ersetzen
     ```
     address: "0.0.0.0",
     ipWhitelist: ["127.0.0.1", "::ffff:127.0.0.1", "::1","192.168.178.xx","192.168.178.xy","192.168.178.xz"], 
     ```
* Neustart des MagicMirror mit `pm2 restart MagicMirror`
* Prüfen der Logfiles etc. auf Fehler

## Bottle Framework einrichten
* Framework installieren
   ```
   pip3 install bottle
   crontab ~/CaravanPi/.crontabs/crontab-pi-initial
   sudo reboot
   ```
* ggf. Anpassungen des Frameworks über ```nano /home/pi/CaravanPi/bottleFramework/bottleCommands.py```

## Ein- / Aus- Schalter installieren & aktivieren
```
sudo cp /home/pi/CaravanPi/pishutdown/pishutdown.py /usr/local/bin
sudo cp /home/pi/CaravanPi/pishutdown/pishutdown.service /etc/systemd/system
sudo systemctl enable pishutdown
sudo systemctl start pishutdown
```

## Bewegungsmelder installieren & aktivieren
```
sudo crontab ~/CaravanPi/.crontabs/crontab-root
touch /home/pi/pir.log
sudo reboot
```
Achtung: Hierbei werden weitere Funktionen in die root crontab geschrieben, die erst in späteren Schritten vollständig eingerichtet werden. Einige Starts von Skripten in der crontab werden damit nicht klappen, das ist vorerst aber irrelevant.

## weitere Skripte automatisch starten
```
crontab ~/CaravanPi/.crontabs/crontab-pi
sudo reboot
```
Achtung: Hierbei werden weitere Funktionen in die crontab des Users pi geschrieben, die erst in späteren Schritten vollständig eingerichtet werden. Einige Starts von Skripten in der crontab werden damit nicht klappen, das ist vorerst aber irrelevant.

## Apache und Konfigurationswebsite einrichten
```
sudo apt-get update
sudo apt-get install apache2
sudo a2enmod cgid
sudo cp /home/pi/CaravanPi/html/apache2-conf/000-default.conf /etc/apache2/sites-enabled
sudo /etc/init.d/apache2 restart
sudo usermod -a -G gpio www-data
sudo apt install php php-mbstring
chmod 666 ~/CaravanPi/defaults/dimensionsCaravan ~/CaravanPi/defaults/gasScaleDefaults1 ~/CaravanPi/defaults/gasScaleDefaults2 ~/CaravanPi/defaults/tankDefaults1 ~/CaravanPi/defaults/tankDefaults2 ~/CaravanPi/defaults/voltageDefaults ~/CaravanPi/defaults/adjustmentPosition ~/CaravanPi/temp/testColor
```

## alle MagicMirror Module für die Sensoren installieren
```
cd ~/MagicMirror/modules
git clone https://github.com/spitzlbergerj/MMM-CaravanPiTemperature
cd MMM-CaravanPiTemperature && npm install && cd ..

git clone https://github.com/spitzlbergerj/MMM-CaravanPiGasWeight
cd MMM-CaravanPiGasWeight && npm install && cd ..

git clone https://github.com/spitzlbergerj/MMM-CaravanPiClimate
cd MMM-CaravanPiClimate && npm install && cd ..

git clone https://github.com/spitzlbergerj/MMM-CaravanPiPosition
cd MMM-CaravanPiPosition && npm install && cd ..

git clone https://github.com/spitzlbergerj/MMM-CaravanPiFillLevels
cd MMM-CaravanPiFillLevels && npm install && cd ..

mv /home/pi/MagicMirror/config/config.js /home/pi/MagicMirror/config/config-ur.js
cp /home/pi/CaravanPi/MagicMirror/config/config.js /home/pi/MagicMirror/config/config.js

pm2 restart all
```

## Temperatursensoren installieren
* 1-wire vorbereiten
   ```
   sudo modprobe wire 
   sudo modprobe w1-gpio 
   sudo modprobe w1-therm
   ```
* 1-wire aktivieren
   ```sudo nano /etc/modules```
   * am Ende der Datei einfügen
      ```
      wire
      w1-gpio
      w1-therm
      ```
* 1-wire auf GPIO Pin 18 legen
   ```sudo nano /boot/config.txt```
   * am Ende der Datei einfügen
      ```
      # Temperature sensor on 1-Wire
      dtoverlay=w1-gpio,gpiopin=18
      ```
## I2C Bus installieren
* Pakete installieren
   ```
   sudo apt-get install python-smbus i2c-tools
   ```
* I2C aktivieren
   ```sudo nano /boot/config.txt```
   * suchen dieser Zeilen, aktivieren bzw. zusätzlich eintragen
      ```
      dtparam=i2c1=on
      dtparam=i2c_arm=on
      ```
* Raspberry Pi neu starten 
   ```sudo reboot```

## Lagesensor installieren
```
pip3 install adafruit-circuitpython-lis3dh
pip3 install adafruit-circuitpython-busdevice
pip3 install adafruit-circuitpython-adxl34x
```

## GPIO Expander installieren
```
sudo pip3 install adafruit-circuitpython-mcp230xx
```

## Logrotate einrichten
* Logrotate konfigurieren
   ```sudo nano /boot/config.txt```
   * am Ende einfügen
      ```
      # CaravanPi
      include /home/pi/CaravanPi/logrotate/logrotate-CaravanPi.conf
      ```
* Logratate vorbereiten und starten
   ```
   sudo chown root.root /home/pi/CaravanPi/logrotate/logrotate-CaravanPi.conf /home/pi/CaravanPi/*/.logrotate.conf /home/pi/CaravanPi/.*/.logrotate.conf
   sudo logrotate --force /etc/logrotate.conf
   ```

### Datensicherung einrichten
```
curl https://rclone.org/install.sh | sudo bash
```

... hier fehlt noch einiges



