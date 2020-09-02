Ein Caravan verfügt in der Regel über folgende Stromversorgung:
- 12 V Versorgung über das Bordsystem des Zugfahrzeugs
- 12 V Versorgung über eine Batterie im Caravan z.B. für den Mover
- 230 V Versorgung über den Stromanschluss am Camping Platz

![CaravanPi - Stromversorgung](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-Gesamtschaltplan-Prinzip.png)

In meinem Caravan ist die Bordbatterie des Caravans, die eigentlich die Mover-Batterie ist, an die Bordelektronik des Caravans über eine selbst entworfene Steuerelektronik angeschlossen. Diese Elektronik koppelt die Mover-Batterie von der Bordelektronik ab, sobald 12 V aus der Fahrzeugbatterie anliegen. Die Mover Batterie muss zudem über einen Schalter erst zugeschaltet werden. Dies dient dem Schutz der Mover Batterie vor unbeabsichtigter Entladung.

Die Bordelektronik wiederum stellt sicher, dass kein Strom aus der 12 V Versorgung entnommen wird, sobald 230 V anliegen. 

Alle Lampen etc. im Wohnwagen sind 12 V gestützt. lediglich der Kühlschrank und die Klimaanlage werden mit 230 V versorgt und dabei betrieben.

Für den Betrieb des CaravanPis bieten sich nun zwei Möglichkeiten an:
- über die 230V Anlage und ein normales Raspberry Pi Netzteil
- über die 12 V Anlage des Caravans und einen Spannungswandler 12 V nach 5 V

Ich habe mich für letzteren Weg entschieden, da der CaravanPi (ggf. ohne Monitor) ja insbesondere schon zum Ausrichten des Caravan funktionieren soll. Als Spannungswandler setze ich den sog. [StromPi V3](https://joy-it.net/de/products/rb-strompi3) ein, da dieser noch eine Reihe weiterer sinnvoller Funktionalitäten bietet, die den Raspberry Pi schützen. Dazu jedoch in einem anderen Kapitel mehr. 