Zunächst beabsichtigte ich, das im Verzeichnis pir enthaltene Skript zur Steuerung der Bewegungserkennung zu verwenden. Inzwischen sind die für Magic Mirror verfügbaren Bewegungserkennungsmodule jedoch so flexibel geworden, dass ihrem Einsatz nichts mehr im Wege steht. Daher wird hier nur die Einrichtung der Bewegungserkennung über ein Magic Mirror-Modul beschrieben.

# Installation des Magic Mirror Modules MMM-PIR-Sensor

Befolgen Sie die Installtionsanweisung des Modules [MMM-PIR-Sensor](https://github.com/paviro/MMM-PIR-Sensor). In der Regel sollten folgende Schritte durchgeführt werden:

````
cd ~/MagicMirror/modules
git clone https://github.com/paviro/MMM-PIR-Sensor.git
cd ~/MagicMirror/modules/MMM-PIR-Sensor
npm install
sudo usermod -a -G gpio pi
sudo chmod u+s /opt/vc/bin/tvservice && sudo chmod u+s /bin/chvt
````

Anschließend ist die ```config.js``` des Magic Mirror unter ```/home/pi/CaravanPi/MagicMirror/config``` zu ergänzen um nachfolgende Zeilen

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

Schließlich muss der Bewegungsmelder angeschlossen werden. Dazu sind Ground und 3.3V entsprechend zu verbinden. Der Datenausgang ist mit dem GPIO Pin BCM25 zu verbinden. Ich verwende einen Radar-Sensor (auf dem Bild hochkant am linken Rand - grün) anstatt eines PIR-Sensors. Die Funktionalität und der Anschluss ist dabei identisch

![CaravanPi - the idea](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPiBoard-PIR-Sensor.jpg)

