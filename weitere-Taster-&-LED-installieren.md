Für eine Reihe von auszulösenden Aktionen installieren wir weitere Taster und LEDs:
- Gasflachenwaage kalibrieren
- Lagesensor kalibrieren
- aktuelle Querlage als waagrecht definieren
- aktivieren des sog. Live Modus während des Caravan-waagrecht-Stellens
- LED zur Anzeige des Live-Modus

Die Taster werden später über diverse Skripts abgefragt, die über die crontab beim Starten des Raspberry Pi aktiviert werden. 

# Taster installieren und anschließen

## Taster zum Kalibrieren der Gasflaschenwaage
Anschließen eines Tasters an GPIO Pin #32 (BCM 12) und an 3.3V für die Gaswaagen-Kalibrierung

## Taster zum Kalibrieren des Lagesensors
Anschließen eines Tasters an GPIO Pin #16 (BCM 23) und an 3.3V für die Lagen-Kalibrierung

## Taster zum Aktivieren des Live-Modus 
Anschließen eines Tasters an GPIO Pin #33 (BCM 13) und an 3.3V für das Aktivieren des Live-Modus

## LED zur Anzeige des Live Modus
Anschließen einer LED über einen entsprechenden Widerstand an GPIO Pin #36 (BCM 16) und an GND für das Anzeigens des Live-Modus

## Taster zum setzen der aktuellen Querlage als Waagrecht  
Anschließen eines Tasters an GPIO Pin #xx  (BCM xxx) und an 3.3V für das Aktivieren des Live-Modus

![Breadboard - Kalibrierungstaster](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-Board-div-taster.jpg)


# Pull-Down Widerstände
An allen Gpio Pins, die als Schaltereingang funktionieren sollen, setzen wir nun njoch 100kOhm Pull-Down Widerstände zum GND ein.

siehe dazu auch https://www.elektronik-kompendium.de/sites/raspberry-pi/2110081.htm

# Funktionstest
Um die Taster testen zu können, starten Sie nachfolgendes Skript:
```
cd ~/CaravanPi/tactileSwitch/
python3 testTactileSwitches.py
```

# Taster automatisch in Betrieb nehmen

crontab

```
# Taster für Kalibrierung Lagesensor und Gaswaage aktivieren
@reboot python3 -u /home/pi/CaravanPi/tactileSwitch/tactileSwitches.py  >/home/pi/CaravanPi/.log/tactileSwitches.log 2>&1
```



# Quellen

Hilfreich ist auch diese Belegungsübersicht der GPIO-Pins: http://raspberrypi.ws/pin3