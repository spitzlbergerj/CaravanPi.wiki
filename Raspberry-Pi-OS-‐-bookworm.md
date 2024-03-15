Das aktuelle Release Raspberry Pi OS bookworm hat bei mir ein paar Schwierigkeiten bedeutet:

### Bildschirm ein- bzw. ausschalten mit vcgencmd display_power

Dieser Schaltvorgang, der beim PIR Sensor zum Ausschalten des Bildschirms benutzt wird, funktionierte nicht mehr. Die Lösung war, den hardware acceleration driver zu ändern von  **vc4-kms-v3d** auf **vc4-fkms-v3d**

Dies muss in der /boot/firmware/config.txt erfolgen.

Das Installationsskript berücksichtigt dies und ändert den Treiber ab