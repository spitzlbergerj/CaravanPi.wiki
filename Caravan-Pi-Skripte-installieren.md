Als nächstes Laden wir die aktuelle Version der Skripte und Daten von CaravanPi auf den Raspberry Pi. Ab jetzt werden Stück für Stück Funktionalitäten in Betrieb genommen. In der Regel sind die dazu notwendigen Skripte und Daten im CaravanPi Verzeichnis enthalten.

# Klonen von github CaravanPi auf den Raspberry
Um alle Skripte von CaravanPi auf Ihrem Raspberry Pi zu installieren/kopieren, nutzen Sie ein Terminal oder eine SSH Session.

Wechseln Sie in das Home-Verzeichnis des Benutzers pi:
```
cd ~
```

Dann klonen Sie dieses Repository:
```
git clone https://github.com/spitzlbergerj/CaravanPi
```

Das Klonen sollte die Struktur des CaravanPi-Verzeichnisses erzeugen und die gesamte Software herunterladen.

# Funktionsprüfung
Nach dem Klonen von CaravanPi sollte sich unter ```/home/pi/``` ein Verzeichnis ```CaravanPi``` befinden. Dieses sollte in etwa folgenden Inhalt haben:

![CaravanPi - Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-Verzeichnisstruktur.jpg)