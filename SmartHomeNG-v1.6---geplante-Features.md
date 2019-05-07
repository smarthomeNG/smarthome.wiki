## Restarbeiten zum Release

- ~~Ursache für dunkle Linien in p-table Elementen finden~~
- ~~Spaltenbreiten anpassen, bspw läuft ein Plugin mit Namen wlan_repeater_1750_garage in die nächste Spalte und überlagert dort den Text!~~
- ~~JWT Renewal implementieren (würde ich noch gerne): Wenn die Hälfte der Lebensdauer des Token um ist, fordert die GUI ein neues Token an. Damit würde bei richtiger Konfiguration der Dauer das Login nicht mehr unerwartet ablaufen~~
- ~~Websockets schließen, wenn man die Seite mit den Grafen verlässt~~
- ~~Plugin-spezifische Logik Parameter~~
- ~~Developer Doku: Nachschauen, warum in usrlocal\smarthome\doc\developer\source\core_modules.rst Zeile 38 xxxxxx steht~~
- ~~Developer Doku: Modul "Dummy" entsorgen~~
- ~~Developer Doku: Restliche Meldungen beim Bau der Doku prüfen~~
- ~~Screenshots der Admin-Interface Doku aktualisieren~~
- ~~Komponenten Update für shngadmin (speziell jquery & tar)~~
- ~~Letzte französische Übersetzungen von Foxi einarbeiten~~
- Evtl: Absicherung der Webinterfaces der Plugins um JWT Token erweitern (damit man da nicht per Basic Auth nochmal anmelden muss) Kann aber auch in die v1.7

# Release Notes für SmartHomeNG v1.6

Die Version 1.6 ist noch nicht released. Teile des Release-Steckbriefs sind jedoch bereits in die Release
Notes in der User Dokumentation überführt. Dieser Teil der Release Notes kann [in den Sources der User-Doku](https://raw.githubusercontent.com/smarthomeNG/smarthome/develop/doc/user/source/release/1_6.rst) 
eingesehen werden.

Weitere Ergänzungen bitte unten auf dieser Wiki Seite eintragen.


# Release-Steckbrief für SmartHomeNG v1.6


### Core:

Catch an error in ``lib.daemon`` where PID read yields a malformed process id and warn about a possible file system problem (especially with Raspberry Pi and SD cards)

* Items:
  * ...

* Logiken:
  * ...

* Plugins:

  * Telegram: Added a plugin parameter ``pretty_thread_names`` that defaults to True for a clearer naming of the sub Threads.
    * updater --> Telegram Updater
    * dispatcher --> Telegram Dispatcher
    * cryptic-id_0 --> Telegram Worker 0
    * cryptic-id_1 --> Telegram Worker 1
    * cryptic-id_2 --> Telegram Worker 2
    * cryptic-id_3 --> Telegram Worker 3

  * mqtt: Bugfix

  * knx: (Bugfix) for knx_cache and knx_init with mutlitple GAs
    Changed definitions to allow lists of GAs for knx_cache and knx_init too 
    (to allow knx_listen with multiple GAs and initialisation of value

* Module:
  * ...


### Plugins - neue Plugins: 

* <Plugin Name>:
  * ...


### Plugins - Plugin Erweiterungen: 

* <Plugin Name>:
  * ...

### Dokumentation

* Anwender Dokumentation
  * ...

* Entwickler Dokumentation
  * ...