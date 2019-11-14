The github CaravanPi package contains the files pishutdown.py and pishutdown.service in the directory pishutdown. To set up a button as on/off switch the following steps and commands have to be executed

- Connecting a button to GPIO Pin #11 (BCM 17) 
- Inserting a diode between pin #11 (BCM 17) and pin #5 (BCM3). Flow direction #11 to #5
- Installing pishutdown.py as a service through the following commands
````
sudo cp /home/pi/CaravanPi/pishutdown/pishutdown.py /usr/local/bin
sudo cp /home/pi/CaravanPi/pishutdown/pishutdown.service /etc/systemd/system
sudo systemctl enable pishutdown
sudo systemctl start pishutdown
´´´´

See also https://www.heise.de/select/ct/2017/25/1512425684709349#titel_1512425684709349_3