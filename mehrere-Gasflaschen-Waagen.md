Am CaravanPi können grundsätzlich mehrere Gasflaschen Waagen angebunden werden. vollständig getestet ist jedoch nur die Anbindung einer Wägezelle.

Die Skripte sind inzwischen (ungetestet) zur Anbindung von zwei Gasflaschen Waagen vorbereitet. Die dafür notwendigen Parameter können in den Konfigurationsdateien für Gasflaschen Waagen hinterlegt werden.

Die Parameter sind:
* GPIO Pin, an dem der Pin DOUT bzw. DT des HX711 angeschlossen ist 
  auf der CaravanPi Platine ist dies Pin 23
* GPIO Pin, an dem der Pin SCK des HX711 angeschlossen ist
  auf der CaravanPi Platine ist dies Pin 24
* Channel des HX711 an dem die entsprechende Wägezelle angeschlossen ist
  auf der CaravanPi Platine ist dies Channel A

Die CaravanPi Platine Version 3 und Version 4 führen nur den Channel A an die mit Gaswaage beschrifteten Klemmen (nachfolgendes Foto 4er-Klemme rechts unten) heran. Soll eine weitere Waage angeschlossen werden, ist etwas Lötarbeit notwendig.

![HX711 mehrere Wägezellen](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-HX711-mehrere-Waegezellen.jpg)  

Auf dem HX711 sind zwei Kanäle anschließbar: Channel A und Channel B. Channel A ist auf die Gaswaagen Klemmen herausgeführt. Channel B ist auf der Platine nicht weitergeführt. 

Eine zweite Wägezelle ist daher zum einen an die Klemmen VCC und GND des Gaswaagen Klemmblocks anzuschließen. Die Datenleitungen sind mit den Channel B Klemmen des HX711 zu verlöten. Dabei ist analog zur Wägezelle eins vorzugehen:

* Wägezellen Kabel rot an die VCC Klemme des Klemmblocks Gaswaage
* Wägezellen Kabel schwarz an die GND Klemme des Klemmblocks Gaswaage
* Wägezellen Kabel grün an den Pin B- des HX711
* Wägezellen Kabel weiß an den Pin B+ des HX711

Achtung: Diese Verkabelung konnte ich noch nicht testen!! 


