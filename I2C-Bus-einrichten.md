Die Klimasensoren werden über den I2C Bus angeschlossen. Auch die GPIO Extender zum Betrieb der LEDs werden über diesen Bus an den CaravanPi angeschlossen.

# Einrichten des I2C-Buses
Um den I2C-Bus über Python ansprechen zu können, müssen zunächst die entsprechenden Bibliotheken geladen bzw. aktualisiert werden:

```
sudo apt-get install python-smbus i2c-tools
```

Das Laden der Module erfolgt über die ```/boot/config.txt```. Diese muss ggf. erweitert werden. Dazu editieren Sie die Datei mit

```
sudo nano /boot/config.txt
```

Suchen Sie nach den folgenden Zeilen. Falls diese nicht schon enthalten sind, fügen Sie sie am Ende ein. 

```
dtparam=i2c1=on
dtparam=i2c_arm=on
```

siehe auch 
https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/
https://www.thomaschristlieb.de/mit-dem-bme280-sensor-luftdruck-temperatur-und-feuchtigkeit-ins-internet-bringen/

# Funktionstest
- Prüfen, ob der I2C-Bus aktiviert ist
   ```
   lsmod | grep i2c_
   ```
   Sie sollten eine Ausgabe wie diese bekommen:
   ```
   i2c_bcm2835            16384  0
   i2c_dev                16384  0
   ```

- Prüfen Sie, ob der I2C Bus in funktion ist und Geräte erkennt
   ```
   i2cdetect -y 1
   ```

   Das Ergebnis sollte z.B. sein
   ```
       0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
   00: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   20: 20 21 -- -- -- -- -- -- -- -- -- -- -- -- -- --
   30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   50: -- -- -- 53 -- -- -- -- -- -- -- -- -- -- -- --
   60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
   70: -- -- -- -- -- -- 76 77
   ```
   Diese Anzeige würde bedeuten, dass an den I2C Adressen 20, 21, 53, 76 und 77 entsprechende Sensoren etc. angeschlossen sind. Falls noch keine Geräte am Bus angeschlossen sind, erscheinen natürlich nur "--".

