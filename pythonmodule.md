# Einrichten des I2C-Buses
Um den I2C-Bus über Python ansprechen zu können, müssen zunächst die entsprechenden Bibliotheken geladen bzw. aktualisiert werden:

```
pip install smbus2
sudo apt-get install i2c-tools
```

# Library für den BME680 installieren
Für den Klimasensor BME680 - ich nutze [diesen Sensor von pimoroni.com](https://shop.pimoroni.com/products/bme680-breakout) ([github](https://github.com/pimoroni/bme680-python), [Pimoroni-learn](https://learn.pimoroni.com/tutorial/sandyj/getting-started-with-bme680-breakout) - muss eine Library installiert werden. Dies machen Sie mit folgendem Kommando:

```
sudo pip install bme680
```
