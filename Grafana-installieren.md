gemäß: https://grafana.com/tutorials/install-grafana-on-raspberry-pi/

```
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```

```
sudo apt-get update
sudo apt-get install -y grafana
```

```
sudo /bin/systemctl enable grafana-server
sudo /bin/systemctl start grafana-server
```

Das Startskript wird dadurch in  /etc/init.d/grafana-server angelegt

Aufrufen mit

http://192.168.178.139:3000
default username admin
default password admin

Passwort neu vergeben


Grafana anpassen damit Anzeige auf MagicMirror möglich ist
```
sudo nano /etc/grafana/grafana.ini
```
Suche nach folgenden Einträgen und ändern wie angegeben (Achtung, vorhandene ";" vor den Zeilen müssen entfernt werden!)
```
[auth.anonymous]
enabled = true 
org_role = Viewer
[security]
allow_embedding = true
```
danach grafana neu starten
```
sudo /bin/systemctl restart grafana-server
```

