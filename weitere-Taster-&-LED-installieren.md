Um später die Gaswaage und den Lagesensor kalibrieren und um die aktuelle Querlage als waagrecht zu definieren sowie um den Live Modus während des Caravan-waagrecht-Stellens aktivieren zu können, bauen wir weitere Taster ein. Die Taster werden anschließend über diverse Skripts abgefragt, das über die crontab beim Starten des Raspberry Pi gestartet werden. Zudem bauen wir noch LEDs zum Anzeigen der unterschiedlichen Stati ein.

# Taster zum Kalibrieren der Gasflaschenwaage
Anschließen eines Tasters an GPIO Pin #32 (BCM 12) und an 3.3V für die Gaswaagen-Kalibrierung

# Taster zum Kalibrieren des Lagesensors
Anschließen eines Tasters an GPIO Pin #16 (BCM 23) und an 3.3V für die Lagen-Kalibrierung

# Taster zum Aktivieren des Live-Modus 
Anschließen eines Tasters an GPIO Pin #33 (BCM 13) und an 3.3V für das Aktivieren des Live-Modus

# LED zur Anzeige des Live Modus
Anschließen einer LED über einen entsprechenden Widerstand an GPIO Pin #36 (BCM 16) und an GND für das Anzeigens des Live-Modus

# Taster zum setzen der aktuellen Querlage als Waagrecht  
Anschließen eines Tasters an GPIO Pin #xx  (BCM xxx) und an 3.3V für das Aktivieren des Live-Modus

  ![Breadboard - Kalibrierungstaster](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi-Board-Switches.jpg)

Hilfreich ist auch diese Belegungsübersicht der GPIO-Pins: http://raspberrypi.ws/pin3