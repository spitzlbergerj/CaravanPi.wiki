Der CaravanPi ist eingebaut und verkabelt, die Klima- und Temperatursensoren sollten plausible Werte anzeigen. Als nächstes kalibrieren wir die Gasflaschenwaage und nehmen die notwendigen Konfigurationen vor.

Dazu stellen Sie die Gasflaschenwaage in Ihren Gaskasten und stellen sicher, dass die Waage sich "frei" bewegen kann, also das Gewicht der Gasflasche aufnehmen kann und nicht am "nach unten ausschlagen" gehindert wird.

# Kalibrieren der Gaswaage
Das Kalibrieren der Waage können Sie über den Taster am CaravanPi Gehäuse vornehmen oder z.B. über ein Smartphone, das im gleichen WLAN angemeldet ist, wie der CaravanPi. Ich erläutere hier beide Varianten, die sich kaum unterscheiden.

Annahmen (nur für Bedienung über SmartPhone):
- CaravanPi ist in einem WLAN angemeldet
- SmartPhone ist im gleichen WLAN angemeldet
- IP Adresse des Caravan ist 192.168.178.155

## Am SmartPhone Konfigurationswebsite aufrufen
Starten Sie am SmartPhone einen Web Browser. Geben Sie dort in die Adressleiste die IP Adresse des CaravanPi ein. Es sollte folgende Anzeige erscheinen:

![Konfigwebsite](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPiConfigWeb-home.png)

wählen Sie den Menüpunkt "Einstellungen Gas-Waage" aus. Es erscheint folgende Website

![Konfigwebsite](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPiConfigWeb-gas-konfig.png)

Tragen Sie nun die abgefragten Werte ein. Die Werte sind in der Regel auf der Gasflasche aufgedruckt oder eingestanzt. Als Anhaltpunkt können diese Werte dienen:  
Flaschentyp|Leergewicht|Füllgewicht
----|----|----
Alu 6 kg|3000 g|6000 g
Alu 11 kg|7000 g|11000 g
Stahl 5 kg|7000 g|5000 g
Stahl 11 kg|13000 g|11000 g

## Kalibrierung vornehmen
Nachdem Sie die bei Ihnen zutreffenden Werte eingetragen und gespeichert haben, kalibrieren Sie die Waage.

Dazu nehmen Sie die Gasflasche von der Waage. Diese solle also so wie geplant im Gaskasten stehen, "frei schwingen" können und unbelastet sein.

Nun drücken Sie entweder den entsprechenden Taster am CaravanPi Gehäuse oder Sie klicken auf der Konfigurationswebsite den Button "Kalibrierung der Gasflaschen-Waage starten".

Nun ist Ihre Gasflaschen-Waage einsatzbereit.

## Gasflasche auf die Waage stellen und messen
Wenn Sie nun die Gasflasche auf die Waage stellen und falls alle Konfigurationswerte richtig eingetragen wurden, sollte der CaravanPi nun die korrekte Füllmenge anzeigen. Messen Sie dies ggf. mit einer Feder- oder Haushaltswaage nach.