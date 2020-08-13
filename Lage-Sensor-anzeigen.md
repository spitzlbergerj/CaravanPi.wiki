Um die Werte des Lagesensors am Magic Mirror anzeigen zu können, gehen Sie wie folgt vor:

# Voraussetzungen
- der Lagesensor ist angeschlossen
- der Funktionstest aus dem vorherigen Kapitel zeigt den oder den Sensor am I2C Bus

# Bibliotheken für den Sensor installieren
Da ich einen Adafruit Sensor nutze, installiere ich deren [Bibliotheken für den ADXL345 3-Achsen Sensor](https://github.com/adafruit/Adafruit_CircuitPython_Bundle).

Die Bibliotheken werden mit nachfolgenden Kommandos installiert:
````
pip3 install adafruit-circuitpython-lis3dh
pip3 install adafruit-circuitpython-busdevice
pip3 install adafruit-circuitpython-adxl34x
````

siehe hierzu auch 
- https://learn.adafruit.com/adxl345-digital-accelerometer/python-and-circuitpython
- https://learn.adafruit.com/adxl345-digital-accelerometer/python-and-circuitpython


# Lagewerte regelmäßig auslesen und aufbereiten
Damit die Lagewerte im Magic Mirror angezeigt werden können, müssen diese aus dem Sensor ausgelesen und aufbereitet werden. Dazu dient das Python Skript ```/home/pi/CaravanPi/position/position2file.py```. Dieses muss nun regelmäßig gestartet werden. Diese Aufgabe erledigt die crontab des Users pi für uns.

Fügen Sie an die crontab des Users pi also die entsprechenden Zeilen an. Dazu starten Sie folgendes Kommando
```
crontab -e
```
Falls Sie gefragt werden, welchen Editor Sie nutzen wollen, wählen Sie am besten ```nano```.
Fügen Sie dann vor dem Webservice bottleFramework nachfolgende Zeilen ein:
```
# Lagesensor auslesen, Zeitsteuerung im Skript inkl. Live Modus
@reboot python3 -u /home/pi/CaravanPi/position/position2file.py -f  >/home/pi/CaravanPi/.log/position2file.log 2>&1
```
Um die Klimasensoren erstmalig manuell abzufragen, starten Sie folgende Kommandos
```
python3 /home/pi/CaravanPi/position/position2file.py
```

# Funktionstest Teil 1
- Führen Sie nachfolgendes Kommando aus
  ``` 
  ls -al /home/pi/CaravanPi/values/BME*
  ```
  Es sollte Ihnen für jeden Sensor eine Datei angezeigt werden
- Führen Sie nachfolgendes Kommando aus
  ``` 
  cat /home/pi/CaravanPi/values/BME*
  ```
  Es sollten Ihnen eine Reihe von Zeilen der Form ```<Sensor-Adresse> <Datum Zeit> <Temperatur> <Luftdruck> <Luftfeuchte>``` angezeigt werden

# Klimawerte am MagicMirror anzeigen

## MagicMirror Modul installieren
Hier für müssen wir dem MagicMirror ein weiteres Modul hinzufügen. Es handelt sich um das Modul [MMM-CaravanPiClimate](https://github.com/spitzlbergerj/MMM-CaravanPiClimate). Installieren Sie dieses, wie in der unter dem Link enthaltenen Installationsanweisung. Es sollten in etwa folgende Kommandos auszuführen sein:
```
cd ~/MagicMirror/modules
git clone https://github.com/spitzlbergerj/MMM-CaravanPiClimate
cd MMM-CaravanPiClimate
npm install
```

Bitte beachten Sie, dass zum Betrieb dieses Moduls das spezielle npm Modul async notwendig ist. Beachten Sie hierzu [diese Hinweise](https://github.com/spitzlbergerj/CaravanPi/wiki/MagicMirror-vorbereiten).

## MagicMirror Modul einbinden
Nun fügen wir das Modul dem MagicMirror hinzu, in dem wir die Datei ```config.js```editieren:
```
nano ~/MagicMirror/config/config.js
```
Nach der letzten vorhandenen Modul-Definition fügen wir nachfolgendes ein:
```
{
	module: 'MMM-CaravanPiClimate',
	header: 'Klimawerte',
	position: 'top_left', // This can be any of the regions.
	config: {
        	valueDir: "/home/pi/CaravanPi/values",
        	updateInterval: 100000, // milliseconds
        	tempUnit: " °C",
        	humUnit: " %",
        	pressUnit: " hPa",
        	tempPrecision: 2,
        	humPrecision: 2,
        	pressPrecision: 2,
        	showDate: true,
        	sensors: [
            	{
                	name: "Innenraum",
                	file: "BME280-96-118",
            	},
            	{
                	name: "Außenbereich",
                	file: "BME280-96-119",
            	},
        	],
        	localeStr: 'de-DE',
        	style: "lines",
    	}
},
```
Eine Erklärung der einzelnen Optionen finden Sie bei der Modulbeschreibung auf github. Bitte beachten Sie, dass die Werte bei ```file```an Ihre Installation angepasst  werden muss. Die korrekten Werte ermitteln Sie durch folgendes Kommando:
```
ls -al ~/CaravanPi/values/BME*
```

Um das Modul anzuzeigen, starten Sie den MagicMirror neu:
```
pm2 restart mm
```


# Funktionstest Teil 2
Nach dem Neustart des MagicMirror sollte das Temperaturmodul angezeigt werden:

![CaravanPi - MagicMirror Modul Klima](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/MMM-CaravanPiClimate-Screendump-Boxlines.jpg)
