## Positionsbestimmung durch einen 3-Achsen-Beschleunigungssensor

Ein 3-Achsen-Beschleunigungssensor wird verwendet, um die Position des Wohnwagens zu bestimmen und anzuzeigen. Der von mir verwendete Adafruit-Sensor ADXL345 hat eine sehr hohe Empfindlichkeit (< 1°). Diese wird aber auch deshalb benötigt, weil die tatsächlichen Neigungswinkel recht klein sind. Bei einem 8 Meter langen Wohnwagen muss es z.B. möglich sein, an den Ecken Abweichungen von weniger als 5 cm zu messen.

Der Sensor misst die Erdbeschleunigung in drei Achsen. Nur zwei der drei Achsen werden zur Bestimmung der Position verwendet. Der Abweichungswinkel wird aus den verschiedenen Beschleunigungswerten über eine Sinusfunktion bestimmt. Daraus lässt sich dann die tatsächliche Abweichung an den Ecken in cm berechnen, sofern die Abmessungen des Wohnwagens und die Abstände des Sensors zu den Aussenwänden und zur Achse bekannt sind. 

Die Schwierigkeit bei der Auswertung der Sensordaten liegt gerade in der Empfindlichkeit des Sensors. Dieser nimmt selbst kleinste Vibrationen wahr. Selbst eine aktivierte Gefriertruhe im Nachbarraum beeinflusste meinen Sensor und konnte gemessen werden. Da es aber auf Genauigkeit ankommt, muss die Auswertesoftware in der Lage sein, Ausreißer zu ignorieren und über mehrere Messungen zu mitteln. So habe ich das Skript für den CaravanPi aufgebaut.
