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

Aufrufen mit

http://192.168.178.139:3000
default username admin
default password admin

Passwort neu vergeben



