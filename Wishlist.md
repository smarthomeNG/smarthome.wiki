Bitte hier die Featurewünsche und sonstige Änderungswünsche notieren:

- Core 
 * Überarbeitung des Loggings
    * Logger je Plugin konfigurierbar machen
    * Loglevel zur Laufzeit änderbar
    * Möglichkeit eigene Logger aus einer Logik zu erzeugen 
 * relative Itempfade erlauben
 * aufgebohrtes CLI mit interaktiven Möglichkeiten wie Interaktiven Modus <- dafür sind auch Änderungen am Core notwendig um keine zirkulären Anhängigkeiten zu erzeugen.
   *  Änderung der Plugin Schnittstelle 
 * Items oder Teile davon während der Laufzeit neu einlesen
 * Multi-Instanz Fähigkeit, speziell für Plugins
 * Möglichkeit Alias-Namen für Items einzurichten, um z.B. mehrere Sichten auf die Items darzustellen (Gebäude-Struktur und Topologie)
 * Möglichkeit Einträge in item.conf mehrzeilig zu machen um widget Einträge lesbarer zu machen (z.B. mit einem '\' am Zeilenende)

- Plugins
 * InfluxDB als Ersatz für SQLite nutzbar machen
 * Benutzerverwaltung für Webseitenzugriff durch SmartVISU 
 * aufgebohrtes CLI (siehe Core)
 * Ausbau der Generierungsmöglichkeiten für SmartVISU Seiten (z.B. Generierung unterschiedlicher Widgets)
 * REST-Plugin 

- Doku 
 * JavaDoc-artige Dokumentation des Cores und der Libs (http://danishmujeeb.com/blog/2012/10/how-to-generate-javadoc-style-documentation-for-python)

- Tools 
  * Item Designer

