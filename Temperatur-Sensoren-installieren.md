CaravanPi liest eine ganze Reihe von Sensoren aus. Um die Nutzung der Sensoren zu ermöglichen, müssen eine Reihe von Voraussetzungen erfüllt sein.

# 1-Wire-Sensoren einrichten
Aktivieren Sie die 1-Wire-Funktionalität mit den folgenden Befehlen

```
sudo modprobe wire 
sudo modprobe w1-gpio 
sudo modprobe w1-therm
```

Überprüfen Sie den Erfolg dieser Befehle mit

```
sudo lsmod
```

Die derzeit aktivierten Module werden hierdurch aufgelistet. wire sollte sich darin wiederfinden.

Desweiteren muss /etc/modules erweitert werden

```
sudo nano /etc/modules
```

Fügen Sie am Ende der Datei die folgenden Zeilen ein

```
wire
w1-gpio
w1-therm
```

Das Laden der Module erfolgt über /boot/config.txt. Diese muss nun ebenfalls erweitert werden

```
sudo nano /boot/config.txt
```

Fügen Sie am Ende der Datei die folgenden Zeilen ein

```
# Temperature sensor on 1-Wire
dtoverlay=w1-gpio
gpiopin=4
```

Dieser Eintrag setzt voraus, dass die Temperatursensoren an GPIO-Pin #4 angeschlossen sind. Es können mehrere Sensoren parallel angeschlossen werden. Ein 4,7-K-Ohm-Widerstand muss zwischen der 3,3-Volt-Leitung und der Datenleitung Pin #4 angeschlossen werden.

![CaravanPi - Temperatursensor](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi-Board-DS18B20.jpg)

Siehe auch http://webnist.de/temperatur-sensor-ds1820-am-raspberry-pi-mit-python/
