# Für Release 1.3 geplante und bereits umgesetzte Features

## Anpassungen des aktuell in DEV befindlich (Pre-)Release Stands

### Ein Blick in die weitere Zukunft (noch offen?).

neue Plugins:
* Wunderground Unterstützung als Plugin

### Steckbrief (was noch nicht im DEV der 1.3 steckt)

Core:
* Für das **`autotimer`**-Attribut von Items können als Angaben für `time` und `value` an Stelle von festen Werten optional Items angegeben werden.
* Für die Item-Attribute **`autotimer`** und **`cycle`** kann gewählt werden, ob die `value` Werte beim Auslösen als String (wie bisher) oder im Typ des Items (bool und num) zugewiesen werden.
* Die Möglichkeiten eine Dauer (time Angabe in den Attributen `autotimer`und `cycle`) anzugeben wurden vereinheitlicht/erweitert.

### Steckbrief (was steckt bereits im DEV der 1.3)

Core:
* Lange Zeilen in Config Dateien (item.conf, plugin.conf) durch Multiline Unterstützung lesbarer/handhabbarer machen. 
* [[Relative Adressierung von Items in Config Dateien | Items:-Relative-Item-Referenzen]]
* Matching von Items basierend auf ihrem Wert
* Logiken zur Laufzeit neu laden und deaktivieren (inkl. Anbindung im CLI und Backend Plugin)
* [[Unterstützung von YAML als einheitliches Konfigurationsformat | Configuration Files]]
* Erweiterte Überprüfung von erlaubten Itemnamen
* allgemeine Datenbankunterstützung (DB-API2 database abstraction layer) in SH.py
* Unterstützung für das Python Modul "math" im Rahmen von eval Ausdrücken
* einbinden externer Drittanbieter Bibliotheken mit der `module_paths` Einstellung in SmartHome Konfiguration

neue Plugins / Pluginerweiterungen: 
* Die Bestands-Plugins wurden zu großen Teilen auf das SmartPlugin migriert und können nun teilweise mehrfach eingebunden werden (Multiinstanzfähigkeit)
* 2N Intercom Plugin
* Amazon Alexa Plugin
* Amazon Dashbutton Plugin
* Database Plugin, welches den o.g. DB-API2 Layer nutzt
* gpio Plugin
* influxdata Plugin
* odlinfo Plugin (Daten zu radioaktiver Strahlung)
* sma em Plugin (Auslesen der Daten des SMA Energy Meters)
* Squeezebox Plugin (Updates, SmartPlugin Migration)
* systemair Plugin (Updates, SmartPlugin Migration)
* xiaomi Mi Flora Plant Sensor Plugin
* yamaha Plugin
* Erweiterungen am Backend Plugin: 
    * evtl. grafische Logikeditierung mit blockly (mind. als Alpha Version), 
      Browser-based Logik-Code-Editor
    * Erweiterte Informationen zu Logiken 
    * Logiken reloaden und speichern
    * pypi Paketcheck inkl. requirements 
    * Informationen zu Plugins
    * Übersetzung auf Polnisch
    * YAML Konverter (das Backend Plugin benötigt dazu ab 1.3 das ruamel.yaml Paket)
* Erweiterungen am AVM Plugin
    * Neue Funktionen get_phone_name und get_call_origin + dokumentierte CURLs dazu.
    * 4 neue AVM_Data_Types: 'wan_current_packets_sent', 'wan_current_packets_received', 'wan_current_bytes_sent', 'wan_current_bytes_received'
* Bugfixes (RTR-Plugin)
