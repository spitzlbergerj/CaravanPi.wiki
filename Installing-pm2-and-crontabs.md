## crontab versus process manager pm2
In the first version the Python scripts for the periodic readout of the sensor values were started by so-called cronjobs, which were created in the crontabs of the users pi and root.

However, when the script for handling the data from the position sensor was supposed to run permanently, the process manager pm2 offered itself as a solution. pm2 is also already installed by Magic Mirror, since Magic Mirror also uses this process monitoring.

The crontabs in the directory .crontabs are still there for historical reasons. However, their activation is no longer necessary.

## Configuration pm2 for CaravanPi
To start the Python scripts for CaravanPi the directory pm2 contains an Ecosystem File. To make this file permanently known in pm2, the following commands have to be executed:

```` 
pm2 start /home/pi/CaravanPi/pm2/ecosystem.caravanpi.js

pm2 save
````

The scripts must then be controlled using the pm2 methods:

````
pm2 list
````
lists all processes controlled by pm2

````
pm2 stop caravanpi
pm2 restart caravanpi
````
Stopping and restarting scripts

## Setting up the crontab for additional automated tasks
In addition to the Python scripts of CaravanPi, other tasks can be started automatically via the crontabs. If you want to use crontabs instead of pm2, activate the corresponding lines in the sample crontabs again. 

### Setting up the crontabs

If cron jobs have already been entered into the existing crontabs, they must be saved in advance so that they can be entered again later. Supplementing existing crontabs with the entries in the sample crontabs is of course also a legitimate option.

The cron jobs necessary for CaravanPi are available in files in the directory .crontabs. With the following commands these are established as crontabs. **Attention: Existing entries will be overwritten!**

````
sudo crontab /home/pi/CaravanPi/.crontabs/crontab-root
crontab /home/pi/CaravanPi/.crontabs/crontab-pi
````