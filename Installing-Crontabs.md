The values from the sensors are read out regularly and stored in special files in the values directory. The Python scripts required to read the sensors are triggered every minute by so-called cron jobs. The cron jobs are scheduled in the crontabs of user root and user pi. 

Usually the python scripts are started every minute. The python script to determine the position is started once during the boot process and then runs permanently.

# Setting up the crontabs

If cron jobs have already been entered into the existing crontabs, they must be saved in advance so that they can be entered again later. Supplementing existing crontabs with the entries in the sample crontabs is of course also a legitimate option.

The cron jobs necessary for CaravanPi are available in files in the directory .crontabs. With the following commands these are established as crontabs. **Attention: Existing entries will be overwritten!**

````
sudo crontab /home/pi/CaravanPi/.crontabs/crontab-root
crontab /home/pi/CaravanPi/.crontabs/crontab-pi
````