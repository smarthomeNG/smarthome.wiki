# Comfoair Plugin (in Erstellung) 

Das Comfoair Plugin bietet Zugriff af eine Zehnder Comfoair 350 oder 500 über einen RS232-IP-Adapter oder direkt über eine RS232-Schnittstelle.

## Grundvoraussetzungen
### Für den Betrieb wird benötigt:
* PC auf dem SmarthomeNG installiert ist und läuft
* Zehnder Comfoair 350 oder 500
* ein RS232-Crossover-Kabel
* Bei direkter Anbindung eine RS232-Schnittstelle
* bei indirekter Anbindung ein RS232-IP-Adapter + LAN-Kabel

## Plugin Konfigurationsparameter
Je nachdem ob eine direkte (über RS232-Schnittstelle) oder indirekte (über RS232-IP-Schnittstelle) Verbindung aufgebaut werden soll müssen die entsprechenden Zeilen auskommentiert werden. 
Das Plugin kann über die folgende Konfiguration in der Datei /usr/local/smarthome/etc/plugins.conf akitviert werden.
Das Beispiel zeigt die indirekte Anbindung unter Verwendung einer RS232-IP-Schnittstelle. 

```
 [comfoair]
    class_name = ComfoAir
    class_path = plugins.comfoair
    kwltype = comfoair350       # Je nach Typ "comfoair350" oder "comfoair500" eintragen
    host = 192.168.*.*          # Hier wird die IP-Adresse der RS232-IP-Schnittstelle angegeben
    port = 5555                 # Hier den Port der RS232-IP-Schnittstelle angeben
    #serialport = /dev/ttyUSB0  # Bei direkter RS232-Verbindung hier die Schnittstellenparameter angeben
```

## Parameter 
  * ...


## Comfoair Items 
* ...

## Beispiel

