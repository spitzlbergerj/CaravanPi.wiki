![CaravanPiLogo](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi-Logo.png)  
# CaravanPi
Der CaravanPi ist ein System zur Messung und Anzeige verschiedener Sensorenwerte in Wohnwagen und Wohnmobilen, wie z.B. Klimawerte, Füllstände und Nivellierungsdaten. Zur Darstellung wird die Software [MagicMirror](https://magicmirror.builders/) verwendet.

## Motivation
In einem Wohnwagen oder Wohnmobil gibt es eine Reihe von Messpunkten. In vielen Fällen werden die Messwerte über die bordeigenen Anzeigen des Herstellers sogar angezeigt. Normalerweise sind die verschiedenen Systeme jedoch unabhängig voneinander und liefern getrennte Anzeigen. Mit diesem Projekt sollen die verschiedenen Messpunkte über ein System (Raspberry Pi) ausgewertet und elegant und konfigurierbar dargestellt werden.

![CaravanPi - die Idee](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi.jpg)

## Messpunkte

Folgende Datenpunkte können vom CaravanPi abgefragt und verarbeitet werden:
- Klimadaten (Temperatur, Luftdruck, Luftfeuchtigkeit) innerhalb und außerhalb des Wohnwagens oder Wohnmobils
- Temperaturdaten im Kühlschrank, vorzugsweise auf verschiedenen Ebenen im Kühlschrank
- Füllstände des Frischwasser- und Fäkalientanks
- Füllstand der Gasflasche
- Lageanzeige des Caravans bzw. des Wohnmobils zur Horizontalen

Die horizontale Lage/Position des Wohnwagens bzw. des Wohnmobils wird durch eine Reihe von RGB-LEDs an den Ecken des Wohnwagens in der Nähe der Eckstützen angezeigt. Unterschiedliche Farben geben an, in welche Richtung der Wohnwagen oder das Wohnmobil gekurbelt werden muss. Zudem wird die Lage als Diagramm auf dem Bildschirm angezeigt.

## Anzeige
Alle Daten sollen auf einem an den Raspberry pi angeschlossenen Monitor mit Hilfe der Software MagicMirror angezeigt werden. Darüber hinaus sollen die Anzeigen auch am **SmartPhone** oder am **Tablet** abgelesen werden können.