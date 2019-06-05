
# Release-Steckbrief für SmartHomeNG v1.7

Hier bitte in den Abschnitten **Core** und **Plugins** die Veränderungen eintragen, die bereits implementiert sind und später in die Release Notes übernommen werden sollen.

## Core:

* ...

* Items:
  * ...

* Logiken:
  * ...

* Plugins:

* Module:
  * ...


## Plugins

### Plugins - neue Plugins: 

* Indego:
  * Ansteuerung von Bosch Indego Rasenmähroboter
  * Smartplugin
* THZ:
  * Ansteuerng von Stiebel Eltron und Tecalor Wärmepumpen LWZ/THZ 30x/40x.
  * Smartplugin

### Plugins - Plugin Erweiterungen: 

* helios:
  * Remove startup error (cycle conversion from num to int fails)
  * Make the data reading/writing 10 times faster (by error 70 instead of 7ms were used in the past)
  * Changed logging of unknown received data (e.g. from noise on bus) to 'info' level
  * Adjusted items.yaml to latest stand, some values are still under development

* <Plugin Name>:
  * ...

### Dokumentation

* Anwender Dokumentation
  * ...

* Entwickler Dokumentation
  * ...