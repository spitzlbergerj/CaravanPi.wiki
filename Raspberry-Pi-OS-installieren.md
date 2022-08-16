Zum Installieren des Betriebssystems **Raspberry Pi OS** auf einer SD Karte, lesen Sie bitte [das aktuelle Handbuch auf raspberrypi.org](https://projects.raspberrypi.org/de-DE/projects/raspberry-pi-setting-up) und gehen Sie danach vor.

# Raspberry Pi OS installieren
Das Installationsverfahren umfasst in der Regel diese Schritte:

- Download der aktuellen Raspberry Pi OS Version
- Flashen einer geeigneten SD-Karte (Ich verwende 16 oder 32 GB Karten)
- Konfigurieren von SSH und Wifi noch bevor die SD karte in den Raspberry Pi eingelegt wird (siehe unten)
- Einsetzen der SD-Karte in den Raspberry Pi
- Erster Start des Raspberry Pi
- initiale Konfiguration (Sprache, Land, Passwort, Wifi-Netze, Software-Update, ...) (siehe unten)
- Neustart des Raspberry Pi

Inzwischen empfiehlt es sich jedoch, den [**Raspberry Pi Imager**](https://www.raspberrypi.com/software/) für die Erzeugung einer SD-Karte zu nutzen. Der Imager ist in der Lage, eine ganze Reihe von Einstellungen schon während des Erzeugens der SD-Karte zu konfigurieren. Klicken Sie dazu nach Auswahl des Raspberry Pi OS (64-BIT) und der SD-Karte auf das Zahnrad-Symbol BEVOR Sie auf Schreiben klicken.

# SSH und Wifi noch außerhalb des Raspberry Pi konfigurieren
_Nur falls der Raspberry Pi Imager mit entsprechenden Einstellungen nicht verwendet wurde:_

SSH und WiFi können gleich nach dem Flashen der Karte eingestellt werden, so dass nach dem Erststart z.B. sofort ein Zugriff via SSH möglich ist. Legen Sie dazu die eben geflashde Karte in den PC ein. Die Karte wird daraufhin gemounted/eingebunden. Wechseln Sie in dieses Laufwerk

## SSH aktivieren
Dazu legen Sie in dem Verzeichnis einfach eine leere Datei mit dem Dateinamen "ssh" an

## Wifi konfigurieren
Dazu legen Sie eine Datei mit dem Dateinamen "wpa_supplicant.conf" an und kopieren folgenden Inhalt in diese Datei:

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=DE

network={
        ssid="IhreWLAN-SSID"
        psk="IhrGeheimesPasswort"
        key_mgmt=WPA-PSK
}
network={
        ssid="IhreZweiteWLAN-SSID"
        psk="IhrGeheimesPasswort"
        key_mgmt=WPA-PSK
}
```

**Hinweis:** Nach der initialen Konfiguration des Raspberry beim ersten Start findet sich die WLAN Konfiguration unter ```/etc/wpa_supplicant/wpa_supplicant.conf```

# initiale Konfiguration des Raspberry Pi
_Nur soweit der Raspberry Pi Imager mit entsprechenden Einstellungen dies nicht bereits erledigt hat:_

Nehmen Sie im Rahmen der initialen Konfiguration nachfolgende Einstellungen vor. Starten Sie dazu z.B. ```sudo raspi-config```oder nutzen Sie die Einstellungen via Bildschirm:

- Stellen Sie das Land, die Sprache und den Standort z.B. auf
  - Deutschland
  - Deutsch
  - Berlin
- Setzen Sie ein sicheres Passworts
- Bildschirm einstellen auf
  - Booten zum Desktop
  - schwarze Ränder entfernen, falls erforderlich
- Eingabe der Wifi-Zugangsdaten, falls nicht bereits oben erledigt
- Durchführen eines Software-Updates für raspi-config
- Setzen Sie den Hostnamen auf "CaravanPi".
- Aktivieren Sie die folgenden Schnittstellen
  - SSH (falls nicht bereits oben erledigt)
  - I2C
  - 1-Wire

# Update aller Pakete
Update der Paketliste
`sudo apt-get update`

Updatet der Pakete
`sudo apt-get upgrade`

# Funktionsprüfung
- Der Raspberry startet und am Bildschirm wird der Desktop angezeigt