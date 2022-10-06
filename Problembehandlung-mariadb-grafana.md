# Grafana - MagicMirror zeigt ein Login-Fenster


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