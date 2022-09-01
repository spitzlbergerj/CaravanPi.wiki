Modul installieren
```
cd ~/MagicMirror/modules
git clone https://github.com/eirikaho/MMM-GrafanaEmbedded.git
```

Config anpassen
nachfolgendes an geeigneter Stelle einfügen
```
{
	 module: 'MMM-GrafanaEmbedded',
		 position: 'top_right', 
		 config: {
				/* Grafana http-Pfad: http://192.168.178.139:3000/d/mef4p9ZVz/caravanpi-temperaturen?orgId=1&viewPanel=1 */
				id: "mef4p9ZVz", 
				host: "192.168.178.139", 
				port: 3000,
				dashboardName: "caravanpi-temperaturen",
				orgId: 1,
				panelId: 1,
				width: "450",
				height: "200",
				refreshRate: "5m",
				from: "now-36h",
				to: "now",
			}
},

```

MagicMirror neu starten
```
pm2 restart all
```