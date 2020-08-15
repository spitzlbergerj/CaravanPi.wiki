Um später die Gaswaage und den Lagesensor kalibrieren zu können, bauen wir weitere Taster ein. Die Taster werden anschließend über ein Skript abgefragt, das über die crontab beim Starten des Raspberry Pi gestartet wird.

- Anschließen eines Tasters an GPIO Pin #32 (BCM 12) und an 3.3V für die Gaswaagen-Kalibrierung
- Anschließen eines Tasters an GPIO Pin #16 (BCM 23) und an 3.3V für die Lagen-Kalibrierung

  ![Breadboard - Kalibrierungstaster](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi-Board-Switches.jpg)

Hilfreich ist auch diese Belegungsübersicht der GPIO-Pins: http://raspberrypi.ws/pin3