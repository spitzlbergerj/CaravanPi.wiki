# Einrichten des I2C-Buses
Um den I2C-Bus über Python ansprechen zu können, müssen zunächst die entsprechenden Bibliotheken geladen bzw. aktualisiert werden:

```
pip install smbus2
sudo apt-get install i2c-tools
```

# Library für den BME680 installieren
ACHTUNG: Nur falls Sie den BME680 statt dem BME280 verwenden!  
Für den Klimasensor BME680 - ich nutze [diesen Sensor von pimoroni.com](https://shop.pimoroni.com/products/bme680-breakout) ([github](https://github.com/pimoroni/bme680-python), [Pimoroni-learn](https://learn.pimoroni.com/tutorial/sandyj/getting-started-with-bme680-breakout) - muss eine Library installiert werden. Dies machen Sie mit folgendem Kommando:

```
sudo pip install bme680
```

# Bibliotheken für den Sensor installieren
Da ich einen Adafruit Sensor nutze, installiere ich deren [Bibliotheken für den ADXL345 3-Achsen Sensor](https://github.com/adafruit/Adafruit_CircuitPython_Bundle).

Die Bibliotheken werden mit nachfolgenden Kommandos installiert:
````
pip3 install adafruit-circuitpython-lis3dh
pip3 install adafruit-circuitpython-busdevice
pip3 install adafruit-circuitpython-adxl34x
````
