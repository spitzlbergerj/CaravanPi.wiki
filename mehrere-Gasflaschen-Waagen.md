Am CaravanPi können grundsätzlich mehrere Gasflaschen Waagen angebunden werden. vollständig getestet ist jedoch nur die Anbindung einer Wägezelle.

Die Skripte sind inzwischen (ungetestet) zur Anbindung von zwei Gasflaschen Waagen vorbereitet. Die dafür notwendigen Parameter können in den Konfigurationsdateien für Gasflaschen Waagen hinterlegt werden.

Die Parameter sind:
* GPIO Pin, an dem der Pin DOUT bzw. DT des HX711 angeschlossen ist 
  auf der CaravanPi Platine ist dies Pin 23
* GPIO Pin, an dem der Pin SCK des HX711 angeschlossen ist
  auf der CaravanPi Platine ist dies Pin 24
* Channel des HX711 an dem die entsprechende Wägezelle angeschlossen ist
  auf der CaravanPi Platine ist dies Channel A

Die CaravanPi Platine Version 3 und Version 4 führen nur den Channel A an die mit Gaswaage beschrifteten Klemmen (nachfolgendes Foto 4er-Klemme rechts unten) heran. Die Version V5 der Platine führt beide Kanäle auf den Gaswaagen Klemmblock. 

Soll an die Platine V3 oder V4 mehr als eine Waage angeschlossen werden, ist etwas Lötarbeit notwendig oder es wird ein zweiter HX711 verwendet.

![HX711 mehrere Wägezellen](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-HX711-mehrere-Waegezellen.jpg)  

Auf dem HX711 sind zwei Kanäle anschließbar: Channel A und Channel B. Channel A ist auf die Gaswaagen Klemmen herausgeführt. Channel B ist auf der Platine nicht weitergeführt. 

Eine zweite Wägezelle ist daher zum einen an die Klemmen VCC und GND des Gaswaagen Klemmblocks anzuschließen. Die Datenleitungen sind mit den Channel B Klemmen des HX711 zu verlöten. Dabei ist analog zur Wägezelle eins vorzugehen:

* Wägezellen Kabel rot an die VCC Klemme des Klemmblocks Gaswaage
* Wägezellen Kabel schwarz an die GND Klemme des Klemmblocks Gaswaage
* Wägezellen Kabel grün an den Pin B- des HX711
* Wägezellen Kabel weiß an den Pin B+ des HX711

Es kann aber auch ein zweiter HX711 eingesetzt werden, um die zweite Wägezelle zu betreiben. Dies ist vermutlich der bessere Weg, da nach meinen Recherchen der Kanal B des HX711 nicht so zuverlässig arbeitet. Dann könnte so verkabelt werden:

* Wägezellen Kabel gemäß Schaltbils Wägezelle an den zweiten HX711 anschließen 
* HX711 Port VCC an die 3,3V Klemme des Klemmblocks Erweiterungen (Klemme 2)
* HX711 Port GND an eine der GND Klemmen des Klemmblocks Erweiterungen (Klemme 15 oder 16)
* HX711 Port SCK an z. B. die Klemme 6 des Klemmblocks Erweiterungen (GPIO Pin 12)
* HX711 Port DT an z. B. die Klemme 7 des Klemmblocks Erweiterungen (GPIO Pin 16)
* in der Gaswaagen Konfigurations-Website die entsprechenden GPIO Ports eintragen und den Kanal auf A setzen

Sollen mehr als zwei Waagen angeschlossen werden, so ist auch das möglich. Hierfür sind weitere HX711 Breakout Boards notwendig. Diese verfügen jeweils über zwei weitere Kanäle. Die Board sind dann an andere noch frei GPIO Pins anzuschließen. In den Konfigurationsdateien für diese Waagen sind diese Pins dann anzugeben. Die Konfigurationswebsite sieht aktuell jedoch nur zwei Waagen vor. Die Konfigurationsdateien können jedoch auch über einen Editor bearbeitet werden. Sie liegen im Directory defaults.


