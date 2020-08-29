Um den Inhalt der Gasflasche angeben zu können, wird eine Wägezelle genutzt. [Hier](Gasflaschen-Waage-bauen) ist beschrieben, wie aus einer Wägezelle eine Gasflaschenwaage gebaut und im Caravan installiert werden kann. Nachfolgend wird davon ausgegangen, dass diese Installation erfolgt ist und am Raspberry das vieradrige Kabel von der Wägezelle anliegt.

***
_**ACHTUNG:**_<br/>
_**Es wurden nachträglich einige Pins verändert, um sicherzustellen, dass alle Kabel zum Bedien-Panel von der "ungeraden GPIO Pin Seite" aus versorgt werden. Dies vereinfacht das Platinenlayout später erheblich. Daher sind einige Fotos nicht mehr korrekt**_
***

# Wägezellen-Wandler HX711 anschließen
Um die Daten der Wägezelle verarbeiten zu können, ist ein Wägezellen 24-Bit-A/D-Wandlerchip HX711 notwendig. Dieser Chip wird mit 4 Pins versorgt: GND, VIN sowie die DAT (BCM 23) und CLK (BCM 24) (siehe Hinweis zu Pin Änderung gegenüber Foto oben) . Die Wägezelle wird über die Pins Red (E+), Black (E-), Green (A-) und White (A+) angeschlossen.

![CaravanPi - HX711](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-Board-HX711-1.jpg)
![CaravanPi - HX711](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-Board-HX711-2.jpg)

(siehe auch: https://tutorials-raspberrypi.com/digital-raspberry-pi-scale-weight-sensor-hx711/)

# Funktionstest
Die Wägezelle und den Wandlerchip testen wir im nächsten Kapitel