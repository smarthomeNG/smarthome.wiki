# Installation auf Raspberry PI 3 

Im KNX-User-Forum hat der User UliSchirm ein kleines HowTo geschrieben um auf Basis des Images von 2013 die Smarthome.py/SmartVISU Kombi auf einem Raspberry PI 3 zu installieren:

1.    Die Image-Datei von [RASPBIAN JESSY LITE](https://www.raspberrypi.org/downloads/raspbian/) herunterladen und aus dem ZIP-File entpacken.
2.    Mit Win32 Disk Imager das Image auf eine microSD Karte (mind. 16GB) schreiben.
3.    Die microSD Karte in den Raspberry PI 3 stecken und ein Mal booten. Anschließend wieder herunterfahren.
4.    Die microSD Karte wieder in den PC stecken. Dort wird ein Laufwerk namens "boot" gemountet. Alle Dateien mit Unterverzeichnis von diesem Laufwerk auf den PC   kopieren.
5.    Das letzte offizielle [smarthome.py/SmartVISU-Image](https://sourceforge.net/projects/smarthome/files/latest/download?source=files) für den Raspberry PI B vom 16.11.2013 hier herunterladen.
6.    Dieses Image nun mit Win32 Disk Imager auf die microSD Karte schreiben (dabei wird alles überschrieben).
7.    Nach dem Schreiben wird ein Laufwerk ohne Namen gemountet mit insgesamt 11 Dateien. Alle Dateien löschen und die in Schritt 4 gesicherten Dateien mit Unterverzeichnis vom PC auf die microSD Karte kopieren.
8.    Die microSD Karte wieder in den Raspberry PI 3 stecken und booten.
9.    Das wars! SmartVISU und smarthome.py laufen. Um die owfs-Dienste zu starten muss eine 1-Wire Hardware am Raspberry PI angeschlossen werden oder ein Fake-Adapter konfiguriert werden.
