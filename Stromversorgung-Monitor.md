# Welcher Monitor ist geeignet?

Der Monitor zeigt in der Regel einen [MagicMirror](https://magicmirror.builders/) Bildschirm an. Der Bewegungssensor schaltet HDMI immer dann ab, wenn über eine gewisse Zeit keine Bewegung erkannt wurde. Der Monitor sollte bei abgeschaltetem HDMI Signal also am besten ein schwarzes Bild anzeigen und möglichst bald in den Standby Modus gehen. Monitore, die bei abgeschaltetem HDMI Signal anders reagieren, sind weniger geeignet. Ich hatte z.B. einen Monitor, der ohne HDMI Signal eine leuchtend blauen Bildschirm anzeigten mit großer Warnanzeige, dass das HDMI Signal fehlt. 

Ich nutze für meine MagicMirrors in der Regel HP Monitore, weil diese die Abschaltung ohne HDMI Signal sauber und schnell hinbekommen.

Für den Einbau im Caravan und für die Nutzung als CaravanPi Monitor suchte ich einen Monitor mit folgenden Eigenschaften:
- Abschaltung ohne HDMI Signal auf schwarzen Bildschirm und möglichst schnell in den Standby
- leichte Bauweise
- VESA Haltung
- 12 V Versorgung möglich

Meine Wahl fiel auf diesen [Monitor](https://smile.amazon.de/gp/product/B07JHFT63N/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1). Ich bin damit sehr zufrieden. Er erfüllt alle oben genannten Anforderungen.

# 12 V Versorgung stabilisieren

Ich musste allerdings feststellen, dass der Monitor recht empfindlich auf Spannungsschwankungen reagiert und sich dann teilweise nicht mehr einschaltet. Daher habe ich vor den Monitor einen Spannungsstabilisator montiert.

Ich nutze diesen [Spannungsstabilisator](https://smile.amazon.de/gp/product/B07H69ZKF6/ref=ppx_yo_dt_b_asin_title_o05_s02?ie=UTF8&psc=1). Mit der Fähigkeit bis zu 6 A zu verarbeiten, kann ich diesen vor Raspberry Pi / StromPi und Monitor setzen.