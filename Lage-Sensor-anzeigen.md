Um die Werte des Lagesensors am Magic Mirror anzeigen zu können, gehen Sie wie folgt vor:

# Voraussetzungen
- der Lagesensor ist angeschlossen
- der Funktionstest aus dem vorherigen Kapitel zeigt den Sensor am I2C Bus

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
Um zu testen, ob das Skript fehlerfrei starten wird, starten Sie es einmal manuell mit nachfolgendem Kommando. Zum Stoppen des Skripts drücken Sie ```CTRL-C```.
```
python3 /home/pi/CaravanPi/position/position2file.py
```
Das Skript sollte keine Fehlermeldungen anzeigen.

# Funktionstest Teil 1
- Führen Sie in einem separaten Terminal nachfolgendes Kommando aus
  ``` 
  ls -al /home/pi/CaravanPi/values/position
  ```
  Es sollte Ihnen für jeden Sensor eine Datei angezeigt werden
- Führen Sie nachfolgendes Kommando aus
  ``` 
  tail -f /home/pi/CaravanPi/values/position
  ```
  Es sollten Ihnen eine Reihe von Zeilen der Form 
```20200820150317 adjusted_tolerant -0.235360 -0.078453 original -0.431493 0.392266 9.571290 last_secondlastX -0.431493 -0.431493 differences 0 1 0 0 -7 -6 -7
```
   angezeigt werden. 

Die jeweils drei Zahlenwerte geben die Lage als x, y, z Wert an. Zunächst die "umgerechneten fehlertoleranten" Werte, dann die Originalwerte aus dem Sensor, dann die vor- und vorvorletzten Werte für x sowie die Unterschiede von der Horizontallage an den sieben LED-Punkten der Karosserie.

# Lagediagramm am MagicMirror anzeigen

## MagicMirror Modul installieren
Hier für müssen wir dem MagicMirror ein weiteres Modul hinzufügen. Es handelt sich um das Modul [MMM-CaravanPiPosition](https://github.com/spitzlbergerj/MMM-CaravanPiPosition). Installieren Sie dieses, wie in der unter dem Link enthaltenen Installationsanweisung. Es sollten in etwa folgende Kommandos auszuführen sein:
```
cd ~/MagicMirror/modules
git clone https://github.com/spitzlbergerj/MMM-CaravanPiPosition
cd MMM-CaravanPiPosition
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
	module: "MMM-CaravanPiPosition",
	position: "top_left",
	header: 'Lage Caravan',
	config: {
		updateInterval: 500,
		sensors: [
			{
				name: "Lagesensor",
				file: "position",
			},
		]
	}
},
```
Eine Erklärung der einzelnen Optionen finden Sie bei der Modulbeschreibung auf github. 

Um das Modul anzuzeigen, starten Sie den MagicMirror neu:
```
pm2 restart mm
```


# Funktionstest Teil 2
Nach dem Neustart des MagicMirror sollte das Lagemodul angezeigt werden:

![CaravanPi - MagicMirror Modul Lage](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/MMM-CaravanPiPosition-Screendump.jpg)
