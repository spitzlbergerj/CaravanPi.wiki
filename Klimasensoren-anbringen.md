# BME280 - Temperatur, Luftfeuchtigkeit und Luftdruck

Der BME280 benötigt zur einwandfreien Funktion "freien Luftzugang". Daher kann er nicht I. Geschlossenen Gehäusen untergebracht werden. Ich habe mir daher aus dem 3D Drucker entsprechende Gehäuse drucken lassen. Auf thingiverse gibt es entsprechende Druckdaten.

![CaravanPi - Gehäuse BME280](
https://cdn.thingiverse.com/renders/87/7e/7c/f6/c5/ab3233d30d8a7b498f7097f913af4c1d_preview_card.jpg) 

## Innensensor 

Der Innensensor kann nun einfach z. B. an der Kleiderschrankwand angebracht und verkabelt werden. 

## Außensensor 

Für den Außensensor ist zunächst ein geeigneter Platz zu ermitteln. Dieser sollte mit einem CAT 7 Kabel erreicht werden können und möglichst regengeschützt sein. 

Ich habe unseren Sensor auf dem Dach angebracht. Auf dem Dach habe ich eine Halterung für unsere zwei LTE Antennen. Zu dieser Halterung werden ohnehin Kabel geführt und die Metallplatte, die den Antennen als sog. Gegengewicht dient, ist gleichzeitig Regen- und Sonnenschutz für den Sensor, der an der wasserdichten Verteilerdose angebracht ist.

![CaravanPi - I2C Extender von Horter & Kalb](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-I2C-Extender2.jpg)

## I2C Verlängerung 

In den Verteilerdosen kommt auch die Horter&Kalb Testplatine unter, die den I2C Bus verlängert. 
