Um die Temperaturen der Temperatursensoren am Magic Mirror anzeigen zu können gehen Sie wie folgt vor:

# Voraussetzungen
- die Temperatursensoren sind angeschlossen
- der Funktionstest aus dem vorherigen Kapitel liefert plausible Werte

# Temperaturwerte regelmäßig auslesen und aufbereiten
Damit die Temperaturwerte im Magic Mirror angezeigt werden können, müssen diese aus den Sensor Dateien ausgelesen und aufbereitet werden. Dazu dienst das Python Skript ```/home/pi/CaravanPi/temperature/temp2file.py```. Diese muss nun regelmäßig gestartet werden. Diese Aufgabe erledigt die crontab des Users pi für uns.

Fügen Sie an die crontab des Users pi also die entsprechenden Zeilen an. Dazu starten Sie folgendes Kommando
```
crontab -e
```
Falls Sie gefragt werden, welchen Editor Sie nutzen wollen, wählen Sie am besten ```nano```.
Fügen Sie dann vor dem Webservice bottleFramework folgende Zeilen ein:
```
# Temperatursensoren alle 60 Sekunden auslesen
* * * * * python3 -u /home/pi/CaravanPi/temperature/temp2file.py  >/home/pi/CaravanPi/.log/temp2file.log 2>&1

```
Um die Temperartursensoren erstmalig manuell abzufragen, starten Sie folgendes Kommando
```
python3 /home/pi/CaravanPi/temperature/temp2file.py
```

# Funktionstest Teil 1
- Führen Sie nachfolgendes Kommando aus
  ``` 
  ls -al /home/pi/CaravanPi/values/28*
  ```
  Es sollte Ihnen für jeden Sensor eine Datei angezeigt werden
- Führen Sie nachfolgendes Kommando aus
  ``` 
  cat /home/pi/CaravanPi/values/28*
  ```
  Es sollten Ihnen eine Reihe von Zeilen der Form ```<Sensor-Adresse> <Datum Zeit> <Temperatur>``` angezeigt werden

