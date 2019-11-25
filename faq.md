# Frequently asked questions:

## How can I test the 1-wire-bus?
````
cd /sys/bus/w1/devices
ls -al
````
There should now be some directorys like 28-**

if not

````
sudo modprobe wire 
sudo modprobe w1-gpio 
sudo modprobe w1-therm
````