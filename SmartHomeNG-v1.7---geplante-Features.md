
# Release-Steckbrief für SmartHomeNG v1.7

Hier bitte in den Abschnitten **Core** und **Plugins** die Veränderungen eintragen, die bereits implementiert sind und später in die Release Notes übernommen werden sollen.

## Core:

* ...

* Items:
  * ...

* Logiken:
  * ...

* Plugins:
  * expand_relativepathes: Wildcards und Listen für begin/endtag möglich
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

* stateengine:
  * Callername beinhaltet nun auch den Namen des SE Items, wodurch ein Auslösen von SE durch andere SE möglich wird
  * Bedingungen können nun auch Listen enthalten, wenn Variablen oder Evals enthalten sind
  * Spezielle Bedingungen wie laststate, min(age) können ebenfalls mittels Listen definiert werden
  * Es ist nun auch das Bedingungsset, das für einen Zustandswechsel verantwortlich war, in einem eigenen Item hinterlegt und mittels var:current.conditionset_id/name abfragbar
  * manual_exclude/include Vergleiche nutzen nun RegEx
  * se_eval ist nun auch zusätzlich zu stateengine_eval möglich
* <Plugin Name>:
  * ...

### Dokumentation

* Anwender Dokumentation
  * ...

* Entwickler Dokumentation
  * ...