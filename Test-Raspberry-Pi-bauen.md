Die Verkabelung am Caravan ist zwar kein Hexenwerk, aber doch nicht ganz unaufwändig. Außerdem werden die Kabel teilweise gepatched, also miteinander verbunden. Da passieren schnell Verkabelungsfehler, die nach Fertigstellung schwer zu finden und womöglich noch schwerer zu korrigieren sind, wenn z.B. alle Durchlässe durch Boden, Decke, Wand im Caravan wieder wasserdicht verschlossen sind. 

Es lohnt sich also zwischendurch immer mal wieder zu testen.

Nun ist der CaravanPi selbst dazu natürlich auch in der Lage. Er ist aber entweder noch mit dem Testaufbau und Breadboard verbunden oder schon in ein Gehäuse verbaut und damit nicht mehr wirklich flexibel einsetzbar. daher habe ich mir einen eigenen Test Raspberry zusammengestellt. Die ist ist mit einen [Breakout Board](https://smile.amazon.de/gp/product/B01M6ZECEW/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1) und ein paar Lötarbeiten schnell erledigt.

# welche Tests sind sinnvoll

Folgende Testmöglichkeiten sehe ich als sinnvoll an
- LED - Test
- 1-Wire Test für die Temperaturfühler im Kühlschrank
- I2C Test für lange Kabel (Klimasensoren)

Womöglich wäre auch noch das Prüfen der Wägezelle sinnvoll, das wird jedoch aufwändiger, warum ich es zunächst mal weggelassen habe.

# Breakout Board erstellen
Wir benötigen auf dem Breakout Board also folgende Funktionalitäten:
- Klemmleiste 4 polig für die RGB-LEDs inkl. Widerstände
- Klemmleiste 3 Polig  für die 1-Wire Tests inkl. Widerstand zwischen 3.3V und Datenleitung
- I2C - Extender für die abgesetzten Klimasensoren

# Raspberry Pi aufsetzen
Dies erläutere ich nur in Stichworten. Die Einzelheiten stehen ja in den Kapiteln zum Grundaufbau und Sensoren
- Raspberry Pi OS auf SD Karte bringen
- ssh aktivieren
- WLAN einrichten
- 1-Wire-Sensoren einrichten (siehe [Temperatur Sensoren installieren](Temperatur-Sensoren-installieren))
- I2C Bus einrichten

# Zusammenbau

# Bedienung über die App RaspController
Um die Tests durchzuführen eignet sich die [Android App RaspController](https://play.google.com/store/apps/details?id=it.Ettore.raspcontroller&hl=de) hervorragend.





