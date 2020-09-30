# Speicherüberläufe vermeiden
Bei über längere Zeit durchlaufenden Systemen sind einige Punkte zu beachten, damit die Systeme wirklich stabil bleiben. Ein wichtiger Punkt, gerader bei Raspberry Pis, ist dabei die Überwachung der Log-Daten. Diese haben mitunter die Tendenz, den möglicherweise geringen Speicherplatz auf der SD Karte vollständig auszufüllen. In Linux gibt es hierzu das sehr elegante Verfahren logrotate, das wir auch im Caravan Pi nutzen wollen.

# Logrotate
Das Verfahren logrotate wird über die Crontab des Users root gestartet. Die zentrale Konfiguration befindet sich in der Datei ```/etc/logrotate.conf```. Die Konfigurationen von einzelnen Projekten befinden sich meist im Verzeichnis ```/etc/logrotate.d```. Die Konfigurationen in diesem Verzeichnis werden automatisch ausgewertet und ausgeführt.

Für den CaravanPi empfehle ich jedoch ein anderes Vorgehen. Die Konfigurationsdatei für logrotate für die Logdaten des CaravanPi lege ich in das Verzeichnis ```~/CaravanPi```. So kann die Konfiguration über git aktualisiert und weiterentwickelt werden.

# Konfiguration für CaravanPi

## Starten von logrotate
Das Verfahren logrotate wird über die crontab des Users root gestartet. 
Dazu ändern wir die Crontab wie folgt:
```
sudo crontab -e
```
Wir nehmen folgende Zeilen auf
```
/etc/logrotate.conf
```

## Konfiguration für allgemeine Logdaten

## Konfiguration für CaravanPi


