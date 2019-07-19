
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

* Indego:
  * Ansteuerung von Bosch Indego Rasenmähroboter
  * Smartplugin
* THZ:
  * Ansteuerng von Stiebel Eltron und Tecalor Wärmepumpen LWZ/THZ 30x/40x.
  * Smartplugin
* Unifi:
  * Ansteuerung und Abfragen von Ubiquiti Netzwerkkomponenten (Switch, AP, verbundene Endgeräte, etc.)

### Plugins - Plugin Erweiterungen: 
* AVM:
  * Bugfixes
  * Multi phone book support for get_calllist, get_contact_name_by_phone_number, and get_phone_numbers_by_name
* helios:
  * Remove startup error (cycle conversion from num to int fails)
  * Make the data reading/writing 10 times faster (by error 70 instead of 7ms were used in the past)
  * Changed logging of unknown received data (e.g. from noise on bus) to 'info' level
  * Adjusted items.yaml to latest stand, some values are still under development

* Kodi:
  * Weitere Kommandos hinzugefügt
  * Verbessertes Threading und Abfragen von Playerinformationen
  * Ermöglichen von Befehlsabfolgen (Makros; derzeit hardcoded)
  * Warteschlange für Befehle, damit keine Kommandos verloren gehen
  * Abwarten einer passenden Antwort und Neu-Senden des Befehls, falls nötig
  * Abfangen von Problemen, wenn mehrere Antworten zeitgleich empfangen werden
  * Ein- und Ausschalten von Kodigeräten und Mute-Befehlen funktioniert nun
  * Besseres Verbindungshandling, Initialisierung beim (Wieder)aufbau der Verbindung, zusätzliche Parameter

* ical:
  * Heruntergeladene Dateien werden nun nach der Domäne benannt und nicht nach dem Online Filenamen
  * Nutzen von Online- und Offline Kalendern funktioniert nun zuverlässig

* simulation
  * Bugfix für NextDay Einträge ohne "\n" beim Abspielen

* squeezebox:
  * Fixed big problem in struct items (they wouldn't load because of the name items)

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

* Pushbullet:
  * Fix sending files (wasnt working on 1.6 release)

* Sonos: (not implemented yet?)
  * Unterstützung von Soundbars und neuen Softwareversionen (>=10.1)

* UZSU:
  * Korrekte Scheduler auch wenn mehrere uzsu items das gleiche name Attribut haben.

* <Plugin Name>:
  * ...

### Dokumentation

* Anwender Dokumentation
  * Detaillierte Infos und Best Practice zu Logging Filtern

* Entwickler Dokumentation
  * ...