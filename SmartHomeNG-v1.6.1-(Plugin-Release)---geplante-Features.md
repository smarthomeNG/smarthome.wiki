
# Release-Steckbrief für SmartHomeNG v1.6.1 (Plugin-Release)

Hier bitte in den Abschnitt**Plugins** die Veränderungen eintragen, die bereits implementiert sind und später in die Release Notes übernommen werden sollen.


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

* Pushbullet:
  * Fix sending files (wasnt working on 1.6 release)

* UZSU:
  * Korrekte Scheduler auch wenn mehrere uzsu items das gleiche name Attribut haben.

