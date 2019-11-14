Set up 1-Wire sensors
	
	According to http://webnist.de/temperatur-sensor-ds1820-am-raspberry-pi-mit-python/
	
	sudo modprobe wire 
	sudo modprobe w1-gpio 
	sudo modprobe w1-therm
	
	Check with 
	
	sudo lsmode
	
	extend /etc/modules
	
	sudo nano /etc/modules
	
	wire
	w1-gpio
	w1-therm
	
	extend /boot/config.txt to start module
	sudo nano /boot/config.txt
	
	# Temperature sensor on 1-Wire
	dtoverlay=w1-gpio
	gpiopin=4
	
	
	Configure I2C
	
	After https://www.thomaschristlieb.de/mit-dem-bme280-sensor-luftdruck-temperatur-und-feuchtigkeit-ins-internet-bringen/
	
	For python 
	sudo apt-get install python-smbus i2c tools
	
	dtparam=i2c1=on
	dtparam=i2c_arm=on
	
	
	Adafruit CircuitPython Library Bundle for ADXL345 3-axis sensor
	
	https://github.com/adafruit/Adafruit_CircuitPython_Bundle
	
	Install with
	pip3 install adafruit-circuitpython-lis3dh
	
	pip3 install Adafruit_CircuitPython_ADXL34x
	
	
	
	Hx711
	
	Cd 
	&lt;font color="#ffff00"&gt;-=https://github.com/tatobari/hx711py=- sync:ßÇÈâÈâ
	
	???? Installing the package 
	python3 setup.py install --prefix /home/pi/.local
	
	??? Or about your own method
	ln --symbolic hx711py/hx711.py .
	
	
	
	MCP23017

	Originally from http://www.gsurf.de/mcp23017-i2c-mit-python-steuern/


