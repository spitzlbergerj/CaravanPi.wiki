# Datensicherung für den CaravanPi notwendig?
Über diese Schritt-für-Schritt-Anleitung kann ein CaravanPi relativ schnell neu aufgebaut werden. Wenn man dann noch eine Kopie der fertig erstellten SD Karte vorrätig hat, ist der CaravanPi schnell wieder lauffähig. Dennoch gibt es auch im CaravanPi einige Daten, die sich zwar selten ändern, aber eben doch ändern. Um den CaravanPi dann dennoch schnell wieder in den letzten Stand versetzen zu können, ist eine Datensicherung sehr hilfreich.

Die Datensicherung sollte natürlich nicht auf dem Raspberry Pi stattfinden, da die SD Karte gerade in einem mobil eingesetzten Raspberry Pi schnell defekt werden kann. Das hier eingesetzte Tool [rclone](https://rclone.org/) bietet eine ganze Reihe von Möglichkeiten, die Daten außerhalb des Raspberry Pi, also auf externen Speichern, zu speichern. 

# Welche Daten sollen gesichert werden?
Die nachfolgend dargestellte Datensicherung speichert nachfolgende Dateien auf einem externen Speicher:
- crontabs der User pi und root
- Defaultwerte des CaravanPi (Verzeichnis ~/CaravanPi/defaults)
- MagicMirror Konfiguration und Cascading Style Sheets Daten (~/MagicMirror/config und .../css)
- das shutdown Skript des Ein/Aus-Tasters
- das Backup Skript selbst

# Installieren und Konfigurieren
## rclone installieren und konfigurieren
Das Skript rclone wird über nachfolgendes Kommando installiert:
```
curl https://rclone.org/install.sh | sudo bash
```

Ein neuer Remote-Speicher kann über nachfolgendes Kommando eingerichtet werden
```
rclone config
```

Für mein Google Drive mache ich nachfolgende Eingaben. Bitte beachten Sie, dass Sie vor diesem Schritt auf der Google Developer Console einen Account anlegen müssen und Ihre client_id und Ihren client_secret ermitteln müssen. Da Google die Verfahrensschritte hierzu immer wieder ändert, gebe ich hier keine Anleitung. Auf der rclone Website findet sich jedoch der Hinweis wie die Schritte aktuell sind.
```
n/s/q> n
name> MeinGoogleDrive
storage> 13
client_id> IhreGeheimeClientID
client_secret> IhrGemeinesPasswort
scope> 1 
root_folder_id> <leer lassen>
service_account_file> <leer lassen>
Edit advanced config? (y/n) n
Remote config, Use auto config? y
```
An dieser Stelle ist eine Sicherheitsüberprüfung erforderlich, die davon abhängt, wie Sie ihr Google Konto gesichert haben. Folgen Sie den Anweisungen, die rclone hier ausgibt. Danach geht es weiter:
```
Configure this as a team drive? n
Yes this is OK y
```

Nach diesen Schritten haben Sie Zugriff auf Ihren Cloudspeicher. Dies können Sie testen mit folgendem Kommando
```
rclone -v lsf MeinGoogleDrive:
```
Nun sollte Ihnen Ihr Google Drive aufgelistet werden.

## Backup-Skript verschieben

## crontab konfigurieren



# C