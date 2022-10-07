# Grafana - MagicMirror zeigt ein Login-Fenster


# Grafana - Datumsformat

change the [date_formats] section of the Grafana config file. For Linux this is usually /etc/grafana/grafana.ini

For example some of the values you can set:
```
[date formats]
full_date = DD/MM/YYYY HH:mm:ss
interval_day = MM/DD
interval_hour = MM/DD HH:mm
interval_minute = HH:mm
interval_month = YYYY-MM
interval_second = HH:mm:ss
interval_year = YYYY
```
ACHTUNG: ";" am Anfang der Zeilen entfernen!

More info:
[Configuration 534](https://grafana.com/docs/grafana/latest/administration/configuration/#date_formats)
Configuration documentation


# Grafana neustart

sudo systemctl restart grafana-server

sudo systemctl status grafana-server


# Grafana erhält keine Daten mehr, SQL Error "Host blocked"

```
sudo mysql -uroot -p
```
```
flush hosts;
```

# phpmyadmin - access denied for root
#1698 - Access denied for user 'root'@'localhost'

Ab Version 5.7 benötigt der Login als root sudo Rechte. Dies kann phpmyadmin nicht abbilden. Deswegen ist in phpmyadmin ein Login als root nicht mehr möglich.
