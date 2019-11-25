# Frequently asked questions:

## How can I test the 1-wire-bus?
````
cd /sys/bus/w1/devices
ls -al
````
There should now be some directorys (symbolic links) like 28-01144f******

the values should be in this files
````
ls -al 28*/w1_slave
cat 28-01144f936caa
````
The output for DS28S20 should be like
````
44 01 4b 46 7f ff 0c 10 a9 : crc=a9 YES
44 01 4b 46 7f ff 0c 10 a9 t=20250
````
The temperature is 20,250 °C

if not

````
sudo modprobe wire 
sudo modprobe w1-gpio 
sudo modprobe w1-therm
````