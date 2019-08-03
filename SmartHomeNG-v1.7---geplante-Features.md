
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
  * Logging: Filter mit regular expressions möglich


## Plugins

### Plugins - neue Plugins: 

* <plugin>:
  * ..

### Plugins - Plugin Erweiterungen: 
* stateengine:
  * Callersource beinhaltet nun den Namen des SE Items, wodurch ein Auslösen von SE durch andere SE möglich wird
  * Neue special Aktion zum Retriggern des SE Items 
  * Bedingungen können nun auch Listen enthalten, wenn Variablen oder Evals enthalten sind
  * Spezielle Bedingungen wie laststate, min(age) können ebenfalls mittels Listen definiert werden
  * Es ist nun auch das Bedingungsset, das für einen Zustandswechsel verantwortlich war, in einem eigenen Item hinterlegt und mittels var:current.conditionset_id/name abfragbar
  * Weiters ist es möglich, Aktionen nur bei bestimmten Bedingungsgruppen auszuführen
  * manual_exclude/include Vergleiche nutzen nun RegEx
  * se_eval ist nun auch zusätzlich zu stateengine_eval möglich
  * Neue Eval Funktionen: get_attributevalue, get_relative_item, get_relative_itemproperty
  * Möglichkeit, Templates zu nutzen
  * Neue Variable: current.action_name
  * Durch se_eval deklarierte Items sind nun universell einsetzbar, auch für min/max/age

* Sonos: (not implemented yet?)
  * Unterstützung von Soundbars und neuen Softwareversionen (>=10.1)

* <Plugin Name>:
  * ...

### Dokumentation

* Anwender Dokumentation
  * Detaillierte Infos und Best Practice zu Logging Filtern

* Entwickler Dokumentation
  * ...