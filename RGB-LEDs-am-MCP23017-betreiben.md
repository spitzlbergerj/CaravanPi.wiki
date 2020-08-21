Die MCP23017 Bausteine erweitern die Anzahl der GPIO Port um jeweils 16 Ports. Da wir am Caravan 7 RGB-LEDs nutzen wollen, die jeweils 3 GPIO-Ports zur Ansteuerung der drei Farben benötigen, müssen wir zwei dieser Bausteine einsetzen. Für die LEDs nutzten wir dann 7*3=21 Ports der zusätzlich gewonnenen 32 Ports.

# Header


![CaravanPi - ADXL345](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/CaravanPi-Board-MCP23017.jpg)

# LED Anschluss
**MCP23017 - 1**
Pin | Farbe| LED
---|---|---
A0 | blau | ―――┐
A1 | rot  | RGB-LED 1
A2 | grün | ―――┘
A3 | blau | ―――┐
A4 | rot  | RGB-LED 2
A5 | grün | ―――┘
A6 | blau | ―――┐
A7 | rot  | RGB-LED 3
B7 | grün | ―――┘

**MCP23017 - 2**
Pin | Farbe| LED
---|---|---
A0 | blau | ―――┐
A1 | rot  | RGB-LED 4
A2 | grün | ―――┘
A3 | blau | ―――┐
A4 | rot  | RGB-LED 5
A5 | grün | ―――┘
A6 | blau | ―――┐
A7 | rot  | RGB-LED 6
B7 | grün | ―――┘
B0 | blau | ―――┐
B1 | rot  | RGB-LED 7
B2 | grün | ―――┘

# Funktionstest
für einen Funktionstest nutzen wir die i2ctools

Voraussetzungen:
- I2C Bus ist aktiv
- MCP23017 ist mit Adresse 0x20 im Bus registriert
- LEDs sind wie oben dargestellt angeschlossen

initiale Abfrage der Register:
```
i2cdump -y 1 0x20
```

Setzen aller Pins auf Bank A und B auf Output
```
i2cset -y 1 0x20 0x00 0x00
i2cset -y 1 0x20 0x01 0x00
i2cset -y 1 0x21 0x00 0x00
i2cset -y 1 0x21 0x01 0x00
```

Nachsehen, wie die Register gesetzt sind:
```
i2cdump -f -y 1 0x20
i2cdump -f -y 1 0x21
```

Um am MCP23017-1 (0x20) alle blauen LED leuchten zu lassen, setzen wir wie folgt:
```
i2cset -y 1 0x20 0x14 0x49
```

Um am MCP23017-2 (0x21) alle blauen LED leuchten zu lassen, setzen wir wie folgt:
```
i2cset -y 1 0x21 0x14 0x49
i2cset -y 1 0x21 0x15 0x01
```


```
i2cset -y 1 0x20 0x14 0xFF
```

