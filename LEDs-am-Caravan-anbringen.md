Das Verbauen der LEDs am Caravan ist einer der aufwändigsten Schritte, da alle LEDs einzeln verkabelt werden müssen. Ich habe mir hier eine Methode ausgedacht, die einigermaßen schnell geht, recht gut funktioniert und auch den Belastungen am Caravan standhalten sollte.

# LEDs anschließen
Ich nutze dazu sog. Dupont Stecker. Es gibt [Sets zum Selbstbau solcher Stecker](https://smile.amazon.de/s?k=dupont+stecker+set&i=electronics&__mk_de_DE=%C3%85M%C3%85%C5%BD%C3%95%C3%91&ref=nb_sb_noss_1). Aus diesen Sets verwende ich die Metallstecker für den LED Anschluss.
![CaravanPi - Metallstecker](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker.jpg)

Das Kabel wird sehr kurz abisoliert

![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker1.jpg)

Dann wird der Stecker aufgeschoben und am Ende über der Isolierung mit einer Zange festgedrückt

![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker2.jpg)

Dann erfolgt das Crimpen nur für das Stück über der Kabelisolierung

![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker-Crimp1.jpg)

![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker-Crimp2.jpg)

![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker3.jpg)

Dann wird das abisolierte Stück eingelötet. Vorsicht, das Lötzinn darf nicht in den Steckerbereich laufen.

![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker4.jpg)

Dann kann darauf sicher eine LED gesteckt werden.

![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Stecker5.jpg)

Schließlich werden alle Kabel mit einem Schrupfschlauch versehen. 

# LED Fassungen am Caravan anbringen
Ich habe Metallfassungen verwendet, die ich an der Karosserie festgeschraubt habe.

## Bug
![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Bug.jpg)

## Heck
![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Heck.jpg)

## Deichsel
![CaravanPi - LED im Testaufbau](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-LED-Einbau-Deichsel.jpg)

# LEDs in die Fassungen schieben

Nun bleibt nur noch die LEDs in die Fassungen zu schieben.

# Funktionstest

Ich habe mir ein [Testgerät](Test-Raspberry-Pi-bauen) gebaut, um die LEDs unabhängig vom CaravanPi testen zu können. Ich habe jede einzelne LED mehrfach getestet:
- Nach Montage der Dupont-Stecker und deren Verschweißung mit Schrumpfschlauch
- Nach Verschmelzung der vier Adern zu einem Strang mit einem größeren Schrumpfschlauch
- Nach Einbau der LED in die LED Fassung

Ich kann nur dazu raten, die Einzeltests durchzuführen. Mit den Testgerät und der App RaspiController ist das schnell und zuverlässig erleidigt. Uns es lohnt sich. Bei einem macht euch sofort auf die Fehlersuche. Ich bin einem Fehler erst später nachgegangen und hatte dann noch Folgefehler zu korrigieren.