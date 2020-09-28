# Spannungsversorgung über die Bordelektronik
Der CaravanPi wird nach der Anfahrt zum Campingplatz unmittelbar zum waagrecht Ausrichten des Wohnwagens bzw. des Wohnmobils benötigt. In der Regel wird dazu der Caravan noch nicht mit dem 230V Netz des Campingplatzes verbunden. Da heutige Caravans aber meist mit einem Mover ausgestattet sind oder ohnehin ein Autark-Paket installiert haben, steht in den meisten Caravans eine 12 V Versorgung zur Verfügung. Diese wird bei mir für den Betrieb des CaravanPi genutzt.

Ich verwende dazu den sog. [StromPi V3](https://strompi.joy-it.net/). Der StromPi V3 kann mit einer kleinen "USV" Batterie ausgestattet werden, so dass er auch ohne Spnnungsversorgung aus dem Caravan kurzzeitig in Betrieb sein kann. Der 12 V Anschluss macht den Einsatz im Caravan sehr flexibel. Außerdem kann über die Pin Header ein Strom von max. 3A abgerufen werden, was für den CaravanPi ideal ist.

Der StromPi verwendet laut Hersteller lediglich folgende Ressourcen des Raspberry Pi:
- 5 V
- Ground
- Pin 8 (GPIO 14 [TXD])
- Pin 10 (GPIO 15 [RXD])

Die beiden Pins werden zur Kommunikation mit dem StromPi verwendet. Da der CaravanPi diese beiden Pins nicht verwendet, kommen sich CaravanPi und StromPi nicht in die Quere.

# Installation StromPi
auf der Website des Herstellers sind hierzu gut Anleitungen. Bitte diese befolgen, da neuere Versionen des StromPi ggf. andere Installationen benötigen. Unten finden Sie meine Methode der Installation

# Konfigurieren

export DISPLAY=:0.0; python3 ~/StromPi3/configGUI/strompi_config_gui.py






# meine Installation und Konfiguration

### serielle Kommunikation installieren und aktiveren
Zunächst folgende Pakete installieren
```
sudo apt-get update
sudo apt-get install python-serial python3-serial
```
Blueetooth-Schnittstelle über die config.txt deaktivieren
```
sudo nano /boot/config.txt
```

Fügen Sie die folgende Zeilen an das Ende der Datei an:
```
# Deaktivieren Bluetooth für StromPi
dtoverlay=pi3-miniuart-bt
enable_uart=1
core_freq=250
```

Aktiveren Sie die serielle Schnittstelle und deaktivieren Sie die serielle Konsole
```
sudo raspi-config
```
Menüpunkt 5 - Menüpunkt P6 - "Nein" - "Ja"
Die Auswahl sollte bestätigt werden mit
```
The serial login shell is disabled                       │
The serial interface is enabled
```
Anschließend rebooten Sie den Raspberry Pi.

Dann geben Sie folgende Kommandos ein
```
sudo apt-get update
sudo apt-get install minicom
sudo minicom -D /dev/serial0 -b 38400
```
 


# Fehlendes in der Dokumentation

![CaravanPi - Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/strompi3-pinout-700x600.png)

Die anschließend beschriebenen Jumper sind auf diesem Bild blau umrandet.  
## Jumper „Reset“
- stammt vom Design des StromPi2 
- in neuer Revision für den PowerOn Button genutzt
- Ohne PowerOn Button keine Funktion und Setting nicht relevant

## Jumper „Auto“
- genutzt für die Energiesparfunktion der Wide Versorgung am Version 1.72 
- Jumper auf "On"
  - Spannungswandler der Wide Versorgung dauerhaft eingeschaltet
- Jumper auf „OFF“ und Energiesparfunktion in der Konfiguration aktiviert
  - Spannungswandler der Wide Versorgung eingeschaltet, wenn eine Versorgungsunterbrechung auf der mUSB Versorgung festgestellt wird
  - System wird mit der gespeicherten Energie aus den Kondensatoren versorgt

## Jumper „Flash“ 
- siehe Dokumentation

## Jumper „CAP“ = "Umschalter Kondensator-Pufferung"
- bindet die Pufferkondensatoren in die Versorgung ein. 
- immer auf „ON“ stecken
- Nur in speziellen Anwendungsfällen ist es erforderlich diesen auf „OFF“ zu stecken

