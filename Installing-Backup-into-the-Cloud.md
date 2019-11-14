Based on _COPY11@artur.klauser/mounting-google-drive-on-raspberry-pi-f5002c7095c2

_COPY11@artur.klauser/mounting-google-drive-on-raspberry-pi-f5002c7095c2

````
curl https://rclone.org/install.sh | sudo bash
````

rclone config

n/s/q -> n -> New remote

name -> <name> -> e.g. googleDrive

Storage ->  12 -> number for Google Drive from the list displayed

client_id -> According to https://rclone.org/drive/#making-your-own-client-id

client_secret

Scope -> 1 -> Full access

root_folder_id -> Leave empty for default

service_account_file		
			
Rclone then as systemd in /etc/systemd/system and not with the user 

And then activate as root 
systemctl enable rclone@gdrive




Create Google ID

https://console.developers.google.com/
New project "CaravanPi
+ Activate APIS and services
Enable Google Drive API
Credentials / Login data