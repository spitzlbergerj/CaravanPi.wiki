Das sogenannte Bottle-Framework wird im CaravanPi verwendet, um Befehle von der Konfigurations-Website mit den Rechten des Benutzers pi zu starten. Damit werden verschiedene Webservices eingerichtet, mit denen später Befehle ausgeführt werden können.

### Einrichtung
```
pip3 install bottle
```

### Nutzung und Steuerung des Bottle Frameworks
Die Konfiguration und Steuerung des Bottle Frameworks finden Sie in folgendem Skript
```
/home/pi/CaravanPi/bottleFramework/bottleCommands.py
```
 Das Bottle Framework selbst wird über die crontab des Benutzers pi gestartet.