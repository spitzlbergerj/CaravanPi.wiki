Um den CaravanPi schließlich nutzen zu können, ohne dass manuell in die Python Skripte eingegriffen werden muss bzw. ohne dass Werte in Dateien editiert werden müssen, erstellen wir eine Website. Über diese können dann die Default Werte gesetzt werden. Folgende Konfigurationen können schließlich über die Webpage vorgenommen werden:

- Gasflaschenwaage
   - Gewicht der leeren Gasflasche (Tara) setzen
   - Gewicht der vollen Gasflasche setzen, damit die prozentuelle Füllung angezeigt werden kann
- xxx

# Webserver installieren
Um eine Website anzeigen zu können, muss zunächst ein Webserver installiert werden. 
_(Es ist mir leider nicht gelungen, den Webserver zu nutzen, den der MagicMirror nutzt. Vielleicht hat dazu ja jemand noch eine Idee, dann könnte man sich ggf. die Installation des Apache Webserver sparen.)_

Der Apache Webserver wird mit nachfolgenden Kommandos installiert:

````
sudo apt-get update
sudo apt-get install apache2
````

Um über den Webserver Skripte starten zu können, muss CGI installiert werden.
````
sudo a2enmod cgid
````
Nach diesem Kommando werden Sie aufgefordert den Apache neu zu starten. Tun Sie dies noch nicht.

Stattdessen geben Sie dem Webserver bekannt, wo die HTML Seiten und die CGI Skripte zu finden sind:
````
sudo cp /home/pi/CaravanPi/html/apache2-conf/000-default.conf /etc/apache2/sites-enabled
````

Nun starten Sie den Apache Webserver neu
````
sudo /etc/init.d/apache2 restart
````

Damit der Webserver die GPIO Pins ansprechen kann, führen Sie folgendes Kommando aus:
````
sudo usermod -a -G gpio www-data
````

Nun installieren wir noch die Programmiersprache PHP, in der die Skripte geschrieben sind, die über die Website aufgerufen werden:
````
sudo apt install php php-mbstring
````

Sieh hierzu auch https://howtoraspberrypi.com/how-to-install-web-server-raspberry-pi-lamp

# Funktionstest
- Rufen Sie die folgende Website auf
   ```
   http://192.168.178.155:80/
   ```
   Sie sollten dann etwa diese Website sehen

   ![CaravanPi - the idea](https://github.com/spitzlbergerj/CaravanPi/raw/master/images/doku/CaravanPi-config-website.jpg)
- 


