Nachdem der I2C-Bus grundsätzlich eingerichtet ist und funktioniert, schließen wir den ersten Sensor daran an:

# Klimasensor BME280 anschließen
Der Klimasensor BME280 wird über 4 Pins versorgt: GND, VIN sowie die I2C-Ports SCL, SCA. Da es sich beim I2C Anschluss um einen Bus handelt, wird auf den Breadboard dies von Anfang an berücksichtigt:

![CaravanPi - BME280](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-Board-BME280.jpg)
GND und VIN sind hierbei unter der Sensorplatine angeschlossen

Falls zwei BME280 Sensoren angeschlossen werden sollen, so muss an einem der Sensoren die I2C Adresse geändert werden. Bitte dazu in den technischen Datenblättern nachsehen. Für meinen Sensor ist der Adresstausch [hier](https://lastminuteengineers.com/bme280-arduino-tutorial/) beschrieben.

# Funktionstest
- Wird der Sensor am Bus erkannt?
   ```
   i2cdetect -y 1
   ```
   Die Anzeige sollte in etwa so aussehen:
   ```
        0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
   00:          -- -- -- -- -- -- -- -- -- -- -- -- --
   10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   70: -- -- -- -- -- -- -- 77
   ```

