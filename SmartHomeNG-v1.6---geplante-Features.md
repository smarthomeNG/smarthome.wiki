# Release-Steckbrief für SmartHomeNG v1.6


### Core:
* ...
* Items:
  * Funktionen des Python time-Packages können nun in eval genutzt werden.
* Logiken:
  * ...
* Plugins:
  * Fehlgeschlagener Import von Modulen in Plugins wird mit einer sinnvollen Fehlermeldung abgefangen und das Plugin wird nicht geladen
  * Bei Multi-Instanz Plugins wird der Name der Plugin-Instanz automatisch zum Logtext hinzugefügt
  * Metadaten:
    * Tool zum Prüfen der Vollständigkeit der Metadaten von Plugins
    * Attribut für den Status des Plgins hinzugefügt ['develop', 'ready', 'qa-passed'] (Hintergrund: Plugins im Status 'develop' sollen nicht in den Releases in den Master übernommen werden.)
    * Attribut **restartable** hinzugefügt (Hintergrund: Kennzeichnung der Plugins für die geplante Funktionalität zum Entladen und neu Laden von Plugins)
    * Abschnitt zur Definition der Funktionen hinzugefügt, die ein Plugin implementiert.
* Module:
  * http:
    * Wechsel auf WebFonts von Font Awesome, wegen Problemen in der Darstellung mit Bootstrap 4.1.2
    * Updates der 3rd Party Komponenten
  * Experimentelle Version eines Admin Moduls hinzugefügt

### Plugins (neue Plugins und Pluginerweiterungen): 
* Xiaomi: 
  * Umbenennung des Plugins von "xiaomi" nach "miflora" 
  * Umbenennung der Itemattribute von "xiaomi_data_type" zu "miflora_data_type"
* AVM: 
  * CURL zum Test von AHA Devices als Codekommentar hinzugefügt
* OpenWeatherMap Plugin
* Nokia Health Plugin
  * Neuimplementierung für OAuth2, und Version 1.0.0 des Nokia Pypi Pakets. **Achtung:** es müssen 4 neue Items erstellt werden. nh_type: access_token, token_expiry, token_type, refresh_token. Diese müssen mit dem Attribut cache als File, oder in einer Datenbank (sqlite, database plugin) zwischengespeichert werden, da sonst das Plugin nach SHNG Neustart erneut OAuth2 durchlaufen muss!
  * Durchlauf des OAuth2 Prozesses von der WebGUI gegen (lokale) Callback-URL (ebenfalls via WebGUI)
  * Englische Version der WebGUI
* Backend:
  * Autocomplete für sinnvolle Pluginmethoden
  * Info beim Autocomplete, ob man ein Plugin oder Item auswählt
  * Neue Sortierfunktion
  * Klammern beim Autocomplete von Items
  * Autocomplete für watch_items
* Database
  * Anzeige der Anzahl der Datensätze pro Tag
* Webservices
  * neuer Parameter für items und itemsets der mit "?mode=..." (val oder full) angehängt werden muss. Der Parameter sorgt dafür, dass die in dem Items konfigurierten Werte für webservices_data ignoriert werden und das zurückgeliefert wird, was in mode steht
### Dokumentation

* Anwender Dokumentation
  * ...

* Entwickler Dokumentation
  * ...
