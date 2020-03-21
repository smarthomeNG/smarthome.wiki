
# Release-Steckbrief für SmartHomeNG v1.7

Hier bitte in den Abschnitten **Core** und **Plugins** die Veränderungen eintragen, die bereits implementiert sind und später in die Release Notes übernommen werden sollen.

## Core:

* Scheduler:
  * crontab: Bugfix: day-ranges erlaubt, mehrere Leerzeichen zwischen crontab Werten werden ignoriert

* Items:
  * ...

* Logiken:
  * ...

* Plugins:
  * expand_relativepathes: Wildcards und Listen für begin/endtag möglich
* Module:
  * Logging: Filter mit regular expressions möglich
  * HTTP: Neue 3rd Party Komponente ChartJS

## Plugins

### Plugins - neue Plugins: 

* Neato Vacuum Robot
* Vacations: German school vacation dates in SmartHomeNG
* GarminConnect: Fetch personal sports data from Garmin Connect portal
* SNMP: query status of network devices via SNMP
* <plugin>:
  * ..

### Plugins - Plugin Erweiterungen: 

* darksky:
  * Moved info from data dict to daily and hourly, expanded struct and docu
* miflora:
  * Added Web Interface with auto update
  * Added support for all three libraries used in Miflora pypi package: gatttool (deprecated), bluepy (recommended), pygatt
  * new default library: bluepy (which needs a new pip package to be installed), instead of gatttool, which is deprecated now
* <plugin>:
  * ..

### Plugins - Plugin Bugfixes: 

* alexa4p3: fixed naming (classname: alexa4p3)
* avm:
  * Extended and corrected logging information
  * Layout optimisations in web interface
  * Thread for monitoring service renamed
  * Fixed Bug for multiinstance handling for network devices. Instance attribute now has to be set for each device child item in attribut "avm_data_type" - also refer to example in README
  * Fixed bug with wrong default value for SSL port (49433 instead if 49443)
* blockly
  * removed unnessesary code 
  * updates to latest blockly code
  * still in early beta
* darksky:
  * Bugfix: In case there exist multiple items for the same plugin instance of darksky, that access the same matchstring, these are now properly treated. Before, only one of those items was updated!

* dashbutton
  * Bugfix: using scapy instead of kamene package now. kamene seems to be unstable unmaintained fork of scapy, which originated from python3-scapy
* dmx
  * is now a smart plugin
* milight
  * is now a smart plugin
  * allows multiple instances
* nuki:
  * Auto update (via Ajax) for Nuki event Item values in Plugin's web interface
* onewire
  * added webinterface
  * attrib ow_addr now accepts alias 
  * owbase extracted into own file
  * internally reorganized
* roomba
  * is now a smart plugin
* rrd
  * is now a smart plugin
* sma_em:
  * Auto update (via Ajax) for Item values in Plugin's web interface
  * Added some English translations
  * Complete redesign of the plugin to use the new way of parsing the datagram as proposed in http://www.eb-systeme.de/?page_id=3005 - compatibility with Homemanager 2.0, but BREAKING change
    * Items are renamed (new STRUCT is now also available)
    * cycle attribute in plugin.yaml instead of time_sleep
* solarlog
  * is now a smart plugin
* speech
  * is now a smart plugin
* squeezebox
  * Bugfix: pause, stop and play items and mode are now updated correctly
* stateengine:
  * Bugfix: create webif folder if not existing 
  * Bugfix: Fixed potential Logger Error
  * Bugfix: Reestablish lost code lines
* uzsu:
  * Requirements fixed

### Dokumentation

* Anwender Dokumentation
  * Detaillierte Infos und Best Practice zu Logging Filtern

* Entwickler Dokumentation
  * ...