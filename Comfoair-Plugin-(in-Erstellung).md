# Comfoair Plugin (in Erstellung) 

Das Comfoair Plugin bietet Zugriff af eine Zehnder Comfoair 350 oder 500 über einen RS232-IP-Adapter oder direkt über eine RS232-Schnittstelle.


## Plugin Konfigurationsparameter
Das Plugin kann über die folgende Konfiguration in der Datei etc/plugins.conf akitviert werden:

```
 [comfoair]
    class_name = ComfoAir
    class_path = plugins.comfoair
    kwltype = comfoair350       # Currently supported: comfoair350 and comfoair500
    host = 192.168.*.*        # Provide host and port if you want to use TCP connection (for a TCP to serial converter)
    port = 5555                 # Port
    #serialport = /dev/ttyUSB0  # Enable this if you want to use a serial connection
```

## Parameter 
  * ...


## Comfoair Items 
* ...

## Beispiel

