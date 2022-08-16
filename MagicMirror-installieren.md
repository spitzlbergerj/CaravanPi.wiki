# Vorgehen nach Anleitung MagicMirror
Um Magic Mirror zu installieren, folgen Sie bitte den Schritten im [aktuellen Handbuch unter MagicMirror.builders](https://docs.magicmirror.builders/getting-started/installation.html). Bitte installieren Sie Magic Mirror mit automatischem Start von Magic Mirror.

Am einfachsten funktioniert dies mit den Skripten von sdetweil auf github: [https://github.com/sdetweil/MagicMirror_scripts](https://github.com/sdetweil/MagicMirror_scripts). Das Installationskommando lautet (Stand August 2022):

`bash -c  "$(curl -sL https://raw.githubusercontent.com/sdetweil/MagicMirror_scripts/master/raspberry.sh)"`

Nach der Installation von Magic Mirror und dem Neustart sollte eine Basisinstallation von Magic Mirror auf dem angeschlossenen Bildschirm erscheinen und sich automatisch aktualisieren. Überprüfen Sie, ob die Sekunden der Zeitanzeige wirklich fließend gezählt werden. Warten Sie einige Zeit, um zu überprüfen, ob die angezeigten Nachrichten aktualisiert werden.

Installieren Sie zu diesem Zeitpunkt keine weiteren Magic Mirror Module und belassen Sie die Konfiguration in der Standardkonfiguration.

# Konfigurationsarbeiten
Bitte beachten Sie, dass Sie für den Betrieb der Wetter Module einen entsprechenden API Key in die config.js des Magic Mirror eintragen müssen. Informationen hierzu finden Sie [hier](https://docs.magicmirror.builders/modules/currentweather.html#current-weather). 

# Funktionsprüfung
- Nach dem Starten fährt Raspberry Pi bis zum Desktop hoch
- Anschließend erscheint automatisch die Standard MagicMirror Anzeige

  ![CaravanPi - the idea](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/MagicMirror-Standard.jpg)

- Der Cursor verschwindet kurz nach dem Starten von MagicMirror
- Der Bildschirmschoner aktiviert sich nicht, MagicMirror bleibt also dauerhaft sichtbar (ca. 15 - 20 Minuten warten)
