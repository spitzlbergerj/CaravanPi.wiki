# Installationsskript

Mit der Version 2 der Software habe ich ein Installationsskript eingeführt, das den überwiegenden Teil der Softwareinstallation erledigt. Um das Skript auszuführen, ist zunächst KEIN Klonen des CaravanPi Repositories notwendig. Das Skript wird das Klonen im Verlauf der Installation automatisch anstoßen.

Es ist vorgesehen, dass Sie das Skript via SSH ausführen, so dass Sie am Bildschirm des Raspberry Pi - soweit vorhanden - die Auswirkungen beobachten können.

Das Installationsskript hat zwei Modi. Ohne einen Aufrufparameter führt es lediglich eine Simulation der Installation durch, verändert am System aber nichts. Erst wenn Sie den Parameter "apply" anfügen, wird die Installation tatsächlich vorgenommen.

Start als Simulation:   
`bash -c "$(curl -sL https://raw.githubusercontent.com/spitzlbergerj/CaravanPi/development/install_CaravanPi.sh)"`

Starten der Installation   
`bash -c "$(curl -sL https://raw.githubusercontent.com/spitzlbergerj/CaravanPi/development/install_CaravanPi.sh)" apply`

Die Installation wird je nach Raspberry Pi Modell und Installationsstand des Raspberry OS bis zu zwei Stunden Zeit benötigen.

Ich habe die Installation viele Male getestet und optimiert. Natürlich konnte ich dabei nicht alle Situationen und Gerätekombinationen ausprobieren, die bei Ihnen vorkommen mögen. Sollte das Skript nicht funktionieren, wäre ich Ihnen dankbar für das Eröffnen eines Issues. Bitte übermitteln Sie mir dazu das Log-File, das während der Installation unter /home/pi/install_CaravanPi.log geschrieben wird.