# **Diese Wiki Seite ist veraltet** 

### Diese Seite wird nicht mehr weiter gepflegt

Die Dokumentation unter www.smarthomeNG.de enthält die aktuellen Informationen. 

# CLI Plugin

Das CLI Plugin bietet einen Zugriff über Telnet auf SmartHomeNG.

Über das Plugin können diverse Befehle an SmartHomeNG zur Auflistung, Debugging und Manipulation von Items, Logiken, Plugins und internen Objekten geschickt werden. 


## Plugin Konfigurationsparameter
Das Plugin kann über die folgende Konfiguration in der Datei etc/plugins.conf akitviert werden:

```
 [cli]
    class_name = CLI
    class_path = plugins.cli
    ip = 0.0.0.0
    port = 2323
    update = True
```

### Parameter 
  * class_name = CLI : Name der Plugin Klasse, für das CLI Plugin muss hier CLI stehen
  * class_path = plugins.cli : Pfad zum Plugin 
  * ip: Netzwerk an das das CLI Plugin gebunden werden soll.
  * port: Port der auf Verbindungen lauschen soll.
  * update: Wenn der Parameter True konfiguriert wird, dürfen über das CLI-Plugin Daten geändert werden.

## Zugriff auf die CLI 
### Linux
`telnet localhost 2323` 
### Zugriff auf die Commandline via Windows / Putty

In Putty bitte folgende Settings beachten, damit der Zugriff auf das CLI Plugin funktioniert:

Session:<br/>
- Connection type -> RAW wählen (nicht Telnet!)<br/>
- Host Namen des Servers eintragen, Port 2323 (oder wie er in der plugin.conf konfiguriert ist)<br/>

Terminal:<br/>
- Implicit CR in every LF -> Haken setzen<br/>

Connection - Telnet:<br/>
- Keyboard sends Telnet special commands -> Haken setzen<br/>
- Return key sends Telnet New Line instead of ^M -> Haken entfernen<br/>

## CLI Befehle 
* ls
* la

## README des Plugins

[[README|https://github.com/smarthomeNG/smarthome/tree/master/plugins/cli]]
