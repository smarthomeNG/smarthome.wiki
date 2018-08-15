# Release-Steckbrief für SmartHomeNG v1.6


### Core:
* ...
* Items:
  * ...
* Logiken:
  * ...
* Plugins:
  * Fehlgeschlagener Import von Modulen in Plugins wird mit einer sinnvollen Fehlermeldung abgefangen und das Plugin wird nicht geladen
  * Metadaten:
    * ...
* Module:
  * http:
    * Wechsel auf WebFonts von Font Awesome, wegen Problemen in der Darstellung mit Bootstrap 4.1.2

### Plugins (neue Plugins und Pluginerweiterungen): 
* Xiaomi: 
  * Umbenennung des Plugins von "xiaomi" nach "miflora" 
  * Umbenennung der Itemattribute von "xiaomi_data_type" zu "miflora_data_type"
* AVM: 
  * CURL zum Test von AHA Devices als Codekommentar hinzugefügt
* OpenWeatherMap Plugin
* Backend:
  * Autocomplete für sinnvolle Pluginmethoden
  * Info beim Autocomplete, ob man ein Plugin oder Item auswählt
  * Neue Sortierfunktion
  * Klammern beim Autocomplete von Items
  * Autocomplete für watch_items
* Database
  * Anzeige der Anzahl der Datensätze pro Tag
* Webservices
  * neuer Paramter für items und itemsets der mit "?mode=..." (val oder full) angehängt werden muss. Der Parameter sorgt dafür, dass die in dem Items konfigurierten Werte für webservices_data ignoriert werden und das zurückgeliefert wird, was in mode steht
### Dokumentation

* Anwender Dokumentation
  * ...

* Entwickler Dokumentation
  * ...

