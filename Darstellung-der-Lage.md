# zu erreichendes Ziel
Der CaravanPi soll beim Ausrichten des Caravans helfen. Dazu soll zum einen die Höhendifferenz in cm zur waagrechten Lage an den Achsen, der Deichsel und an den vier Ecken des Wagens angezeigt werden. Diese Anzeige hilft gerade vor dem Beginn des Ausrichtens für eine erste Einschätzung, was alles notwendig sein wird, um eine waagrechte Lage zu erreichen. Gerade bei Wohnmobilen kann diese Anzeige zum Einrichten der Auffahrkeile sehr helfen. Das trifft natürlich auch bei Caravans zu.

Neben dieser Höhendifferenzanzeige sollen LEDs an den Achsen, an der Deichsel und an den Ecken beim "Kurbeln" helfen, um die Annäherung an die Waagrechte zu signalisieren.

# Lösung
Die horizontale Position des Wohnwagens bzw. des Wohnmobils wird im CaravanPi durch den 3-Achsen-Beschleunigungsmesser bestimmt. Dieser zeigt die jeweilige Erdbeschleunigung für die Achsen x, y und z in m/s² an. Mit dem Wissen, dass die angezeigte maximale Beschleunigung pro Achse ca. 10,3 m/s² beträgt, können diese Werte zur Bestimmung des Positionswinkels für die Längs- und Querachse des Wohnwagens verwendet werden.

Aufgrund der Abmessungen eines mittleren bis großen Wohnwagens ergeben sich aus den Winkeln entsprechende Korrekturen an den Ecken des Wohnwagens, die dort mittels RGB-LEDs angezeigt werden. Um die Anzeigen intuitiv wahrnehmen zu können, habe ich die Anzeigefarbe Blau (= Himmel) für eine zu hohe Position gewählt. Eine zu niedrige Position der Ecke wird als grün (= Wiese) angezeigt. Eine Position in der Nähe der horizontalen Position wird durch blinkende blaue oder grüne LEDs angezeigt. Die horizontale Position selbst wird als rot angezeigt. Es können also die Anfangsfarben einer RGB-LED verwendet werden. Eine Farbmischung ist nicht erforderlich.

Ich habe insgesamt 7 RGB-LEDs am Wohnwagen vorgesehen:

![LED states](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/LED-Matrix.jpg)

Dabei zeigen vier LEDs die Position an den vier Ecken des Wohnwagens an. Zwei LEDs zeigen die Position des Wohnwagens auf der Achse in Querrichtung an. Und eine LED zeigt die Position des Wohnwagens auf der Deichsel in Längsrichtung an.

# konkreter Einsatz
## erste Analyse
Nachdem das Fahrzeug auf dem Wunschstellplatz abgestellt wurde, kann über die Anzeige der Höhendifferenz entschieden werden, ob der Wohnwagen bzw. das Wohnmobil tatsächlich an dieser Stelle ausgerichtet werden kann und soll. Ggf. wird das Fahrzeug anders positioniert.

Die Anzeige der Höhendifferenz erfolgt auf dem montierten Bildschirm:
![CaravanPi - MagicMirror Modul Lage](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/MMM-CaravanPiPosition-Screendump.jpg)

## Ausrichten über Auffahrkeile, Hebekissen und Kurbelstützen
Die konkrete Ausrichtung des Wohnwagens bzw. Wohnmobils wird durch die 7 montierten LEDs unterstützt. 

### Achse (Querrichtung) in die Waagrechte bringen
Der Wohnwagen wird zunächst durch Anheben eines der Reifen, z.B. mit einem [Hebekissen] (https://www.emukairlift.de/) oder mit Auffahrkeilen, in Querrichtung in die horizontale Lage gebracht. Natürlich kann auch der höhere Reifen "eingegraben" werden. Dazu achtet man auf die LED am Reifen, die in der Regel von dauerhaft grün über blinkend grün nach rot wechseln wird.

### Fahrzeug in Längsrichtung in die Waagrechte bringen
Nun wird der Wohnwagen über das Bugrad an der Deichsel in Längsrichtung in die horizontale Lage gebracht. Die LED an der Deichsel wird dazu über dauerhaft blau/grün über blinkend blau/grün nach rot gebracht.

Nun sollten eigentlich alle LEDs auf rot stehen. Ggf. an der Achse oder der Deichsel nachtarieren.

### Kurbelstützen auf Spannung bringen
Nun können die vier Kurbelstützen auf Spannung gebracht werden. Auch dabei helfen die LEDS an den vier Eckstützen.

### Wohnwagen oder/und Wohnmobil
Die Positionsbestimmung ist für Wohnwagen optimiert. Sie kann aber sicherlich mit kleinen Modifikationen in der Vorgehensweise und ggf. in der Inatallation auch gut für Wohnmobile angepasst werden.