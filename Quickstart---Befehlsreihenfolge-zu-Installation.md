## Hinweis 

_Diese Übersicht befindet sich gerade im Aufbau und ist noch nicht vollständig!_
Bitte nutzen Sie diese Befehlsreihenfolge lediglich als Referenz. Arbeiten Sie beim Neuaufbau eines CaravanPis die einzelnen Kapitel nacheinander durch. Sie enthalten wichtige Hinweise zur Verkabelung, zum Testen der Aufbauten usw., die in dieser Übersicht NCIHT enthalten sind.

### Raspberry Pi
* Verwenden Sie mindestens einen Raspberry Pi 3 B+

### Grundsätzliche Installation Raspberry Pi

* Erstellen einer SD Karte mit **Raspberry Pi Imager**
   * Betriebssystem --> Raspberry Pi OS (other) --> Raspberry Pi OS (64-bit)
   * Zahnradsymbol
      * Hostname: "CaravanPi"
      * SSH aktivieren --> Password verwenden
      * Benutzername und Passwort setzen --> Benutzer "pi"
      * Wifi einrichten --> SSID und Passwort eintragen
      * Spracheinstellungen festlegen
         * Zeitzone: Europe/Berlin
         * Tastaturlayout: de
* SD Karte in den Raspberry Pi einlegen, Raspberry mit Strom versorgen
* per SSH auf dem Raspberry Pi einloggen, verwenden Sie hierzu z.B. **Bitvise SSH Client** auf einem Windowsrechner
* Führen Sie `sudo raspi-config` aus
   * ...
   * ...
* Starten Sie den Raspberry Pi neu, z.B. mit `sudo reboot`

### MagicMirror installieren
* `bash -c  "$(curl -sL https://raw.githubusercontent.com/sdetweil/MagicMirror_scripts/master/raspberry.sh)"`
   * pm2 für automatischen Start verwenden
   * Screen saver abschalten






