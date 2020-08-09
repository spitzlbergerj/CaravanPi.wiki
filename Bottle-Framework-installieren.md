Das sogenannte Bottle-Framework wird im CaravanPi verwendet, um Befehle von der Konfigurations-Website mit den Rechten des Benutzers pi zu starten. Damit werden verschiedene Webservices eingerichtet, mit denen später Befehle ausgeführt werden können.

### Einrichtung
Um das Bottle Framework auf Ihrem Raskpberry Pi zu installieren, nutzen Sie ein Terminal oder eine SSH Session.

```
pip3 install bottle
```

### Nutzung und Steuerung des Bottle Frameworks
Die Konfiguration und Steuerung des Bottle Frameworks befindet sich in folgendem Skript, das nach dem nächsten Installationsschritt verfügbar sein wird.
```
/home/pi/CaravanPi/bottleFramework/bottleCommands.py
```
 Das Bottle Framework selbst wird über die crontab des Benutzers pi gestartet.