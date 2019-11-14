First, I intended to use the script contained in the directory pir to control motion detection. In the meantime, however, the motion detection modules available for Magic Mirror have become so flexible that nothing stands in the way of their use. Therefore only the setup of the motion detection via a Magic Mirror module is described here.

# Installation of MMM-PIR-Sensor in Magic Mirror

see also the installation instructions at [MMM-PIR-Sensor](https://github.com/paviro/MMM-PIR-Sensor)

````
cd ~/MagicMirror/modules
git clone https://github.com/paviro/MMM-PIR-Sensor.git
cd ~/MagicMirror/modules/MMM-PIR-Sensor
npm install
sudo usermod -a -G gpio pi
sudo chmod u+s /opt/vc/bin/tvservice && sudo chmod u+s /bin/chvt
````

In the config.js of Magic Mirror the following has to be added

````
{
	module: 'MMM-PIR-Sensor',
	config: {
		sensorPin: 25,
		sensorState: 1,
		powerSaving: 1,
		powerSavingDelay: 30, // 30 Sekunden bis power off
		powerSavingNotification: true,
		powerSavingMessage: "Bildschirm wird ausgeschaltet",
	}
}
````
This description assumes that the data input of the sensor has been connected to GPIO pin BCM25.
