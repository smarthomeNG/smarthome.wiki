# Entwicklerdokumentation

Seit Release steht eine englischsprachige EntwickleräDokumentation unter [www.smarthomeNG.de](www.smarthomeNG.de) zur Verfügung.

# Für Release 1.3 geplante und bereits umgesetzte Features

## Anpassungen des aktuell in DEV befindlich (Pre-)Release Stands

### Steckbrief (was steckt bereits im DEV der 1.3)

#### Core:
* Lange Zeilen in Config Dateien (item.conf, plugin.conf) durch Multiline Unterstützung lesbarer/handhabbarer machen. 
* [[Relative Adressierung von Items in Config Dateien | Items:-Relative-Item-Referenzen]]
* Matching von Items basierend auf ihrem Wert
* Logiken zur Laufzeit neu laden und deaktivieren (inkl. Anbindung im CLI und Backend Plugin)
* [[Unterstützung von YAML als einheitliches Konfigurationsformat | Configuration Files]]
* Erweiterte Überprüfung von erlaubten Itemnamen
* Unterstützung für das Python Modul "math" im Rahmen von eval Ausdrücken
* einbinden externer Drittanbieter Bibliotheken mit der `module_paths` Einstellung in SmartHome Konfiguration
* Für das **`autotimer`**-Attribut von Items können als Angaben für `time` und `value` an Stelle von festen Werten optional Items angegeben werden.
* Für die Item-Attribute **`autotimer`** und **`cycle`** kann gewählt werden, ob die `value` Werte beim Auslösen als String (wie bisher) oder im Typ des Items (bool und num) zugewiesen werden.
* Die Möglichkeiten eine Dauer (time Angabe in den Attributen `autotimer`und `cycle`) anzugeben wurden vereinheitlicht/erweitert.

#### neue Plugins / Pluginerweiterungen: 
* Die Bestands-Plugins wurden zu großen Teilen auf das SmartPlugin migriert und können nun teilweise mehrfach eingebunden werden (Multiinstanzfähigkeit)
* 2N Intercom Plugin
* Amazon Alexa Plugin
* Amazon Dashbutton Plugin
* Database Plugin, welches den o.g. DB-API2 Layer nutzt - Installations-/Migrationsanleitung siehe [[hier | https://github.com/smarthomeNG/smarthome/wiki/Database-Plugin---Guide-f%C3%BCr-MySQL-MariaDB]]
* gpio Plugin
* DWD Plugin: Bugfix für die forecast Methode
* Helios / Vallox KWL Plugin
* influxdata Plugin
* odlinfo Plugin (Daten zu radioaktiver Strahlung)
* sma em Plugin (Auslesen der Daten des SMA Energy Meters)
* Squeezebox Plugin (Updates, SmartPlugin Migration)
* systemair Plugin (Updates, SmartPlugin Migration)
* xiaomi Mi Flora Plant Sensor Plugin
* yamaha Plugin
* Traffic (Google Directions API) Plugin
* MVG_Live Plugin
* Logitech Harmony Plugin 
* Nuki Lock Plugin
* Wunderground Plugin
* Join API Plugin
* Kostal Plugin (zusätzlich zum HTML-Format wird nun das JSON-Format unterstützt - Feldnamen haben sich geändert!)
* NUT Plugin
* KNX Plugin: Feature Pollen einer GA (via knx_poll)
* Erweiterungen am Backend Plugin: 
    * Übersetzung auf Polnisch
    * Systeminfo
        * pypi Paketcheck inkl. requirements 
    * Dienste
        * Konverter implementiert um Konfigurations-Snippets vom CONF-Format zum YAML-Format zu konvertieren
    * Logiken
        * Browser-based Logik-Code-Editor
        * Erweiterte Informationen zu Logiken 
        * Logiken reloaden und speichern
        * Beim Reload von Logiken wird die Konfiguration aus etc/logics.conf (bzw. etc/logics.yaml) neu eingelesen und ausgewertet
    * Plugins
        * Informationen zu Plugins erweitert
    * Logging
        * Liste der konfigurierten Logger mit der Möglichkeit alle konfigurierten Logfiles anzuzeigen
* Erweiterungen am AVM Plugin
    * Neue Funktionen get_phone_name und get_call_origin + dokumentierte CURLs dazu.
    * 4 neue AVM_Data_Types: 'wan_current_packets_sent', 'wan_current_packets_received', 'wan_current_bytes_sent', 'wan_current_bytes_received'
    * Neue Methode: get_phone_numbers_by_name
* RTR-Plugin: Bugfixes
* visu_websocket
    * Funktion url() hinzugefügt, um bei smartVISU Clients einen Seitenwechsel zu veranlassen. (Benötigt einen modifizierten io_smarthome.py.js Treiber in der smartVISU 2.8 oder die noch nicht releaste smartVISU 2.9)

## Was wurde geändert

- OpenEnergyMonitor: Das Plugin Verzeichnis ist jetzt lower-case

## Was ist nicht mehr enthalten

- visu-Plugin entfernt
- modbus-Plugin entfernt
