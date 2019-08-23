The entire project is based on a **Raspberry Pi 3 Model B+** with various sensors and corresponding software. Of course you can also use other components than the ones listed here. The brand names are only examples.

I used the following sensors for my setup:
- Single point load cell for weighing the gas cylinder ([Bosche H10A for 20 kg](https://www.bosche.eu/en/scale-components/load-cells/single-point-load-cell/single-point-load-cell-h10a)) 
- hx711 for evaluating the signals from the load cell ([ARCELI CJMCU-711 HX711](https://smile.amazon.de/gp/product/B07MY2PBY4/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1))
- ADXL345 Triple-Axis Accelerometer to determine the position of the caravan ([Adafruit ADXL345](https://smile.amazon.de/gp/product/B01BT4N9BC/ref))
- BME280 Barometric sensor for temperature, humidity and air pressure ([AZDelivery GY-BME280](https://smile.amazon.de/gp/product/B07FS95JXT/ref))
- DS18B20 Temperature sensor encapsulated in stainless steel [AZDelivery 1M Cable DS18B20](https://smile.amazon.de/gp/product/B075FYYLLV/ref)
- RGB LED to indicate the tilt angle 
- various buttons, resistors, diodes

## Software

Different Python scripts are used to read out the different sensors. They read out the values and write them to different files with current time stamps. Thus, on the one hand, the current value display is possible and on the other hand, history data can be graphically displayed in a later expansion step.

For the display of all information the grandiose software [MagicMirror](https://magicmirror.builders/) is used. This software, which runs on modules, can be designed very flexibly and also comes with a number of existing modules that can usefully supplement the display in the caravan and motorhome. For the display of the sensor data own MMM modules ([MMM-Caravan](https://github.com/spitzlbergerj/MMM-Caravan)) were developed.


## Installation Raspberry Pi incl. MagicMirror

The repository MagicMirror describes the installation of a Raspberry Pi incl. the MagicMirror base very well. Please use this [manual](https://github.com/MichMich/MagicMirror#raspberry-pi).

## Installation of other libraries used

### I2C Bus

### Sensor libraries

### Adafruit CricuitPython


## Hardware structure

### Construction of a scale for gas cylinders

### Extension GPIO Pins on the Raspberry Pi

### Extension of the I2C bus

### One-Wire devices like the temperature sensors


## Housing construction

