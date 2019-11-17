CaravanPi reads a whole range of sensors. In order to enable readout, a number of prerequisites must be met.

# Set up 1-Wire sensors

Activate the 1-Wire functionality with the following commands
````
sudo modprobe wire 
sudo modprobe w1-gpio 
sudo modprobe w1-therm
````
The success of these commands can be checked with : 
````
sudo lsmode
````
The currently activated modules should now be listed here.

Now /etc/modules must be extended
````
sudo nano /etc/modules
````
Insert the following lines at the end
````
wire
w1-gpio
w1-therm
````
Loading the modules is done by /boot/config.txt. This must now also be extended
````
sudo nano /boot/config.txt
````
Insert the following lines at the end
````
# Temperature sensor on 1-Wire
dtoverlay=w1-gpio
gpiopin=4
````

This entry assumes that the temperature sensors are connected to GPIO pin #4. Several sensors can be connected in parallel. A 4.7 K-Ohm resistor must be connected between the 3.3 Volt line and the data line pin #4.

See also http://webnist.de/temperatur-sensor-ds1820-am-raspberry-pi-mit-python/


# Configure I2C

In order to address the I2C bus via python, the corresponding library must be loaded:

````
sudo apt-get install python-smbus i2c tools
````

Loading the modules is also done by /boot/config.txt. This must now also be extended
````
sudo nano /boot/config.txt
````
Insert the following lines at the end
````
dtparam=i2c1=on
dtparam=i2c_arm=on
````

see also https://www.thomaschristlieb.de/mit-dem-bme280-sensor-luftdruck-temperatur-und-feuchtigkeit-ins-internet-bringen/

At the end control it with

````
i2cdetect -y 1
````
the result should be
````
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: 20 21 -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- 53 -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- 76 77
````

ID 20 = MCP23017 - 1

ID 21 = MCP23017 - 2

ID 53 = ADXL345

ID 76 = BME280 - 1

ID 77 = BME280 - 2



# Install Adafruit Python Library Bundle for ADXL345 3-Axis Sensor

The Adafruit Library at https://github.com/adafruit/Adafruit_CircuitPython_Bundle is used to control the ADXL345. 

This is installed with the following commands:
````
pip3 install adafruit-circuitpython-lis3dh
pip3 install Adafruit_CircuitPython_ADXL34x
````


# Sensor Hx711 for reading out the gas cylinder scale

The required Python scripts are included in the CaravanPi package. Nothing has to be installed or downloaded separately.

The scripts used in CaravanPi are derived from this package: https://github.com/tatobari/hx711py. However, the Python scripts were ported to python3 and slightly modified.


# Increase the GPIO pins with MCP23017

To use the Port Extender in python an additional library is required. This is installed with the following commands.

````
sudo apt-get update
sudo apt-get install python-smbus
````