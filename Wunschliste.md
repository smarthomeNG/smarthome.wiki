Auf dieser Seite sollen Ideen für zukünftige Releases und Features von SmartHomeNG gesammelt werden.

# Weiterentwicklung im Kern
- Module zur Erweiterung der Funktionalität
- dpt3 dimmen
- Rechteverwaltung auf User und Gruppenbasis für externen Zugriff
- Generisches REST API um andere Visu oder zusätzliche Programme einbinden zu können
- Mehrere Instanzen
- Unterstützung für Items die über mehrere Zeilen hinweg definiert werden (für bessere Lesbarkeit) -> ist in v1.3 enthalten
- Unterstützung von YAML als Konfigurationsformat -> ist in v1.3 enthalten
- Relative Pfadangaben für Items -> ist in v1.3 enthalten
- Item Schablonen (Templates) für Plugins (was ist dafür im Cor zu tun? msinn)
- Multihost Modus (was auch immer das genau heißt?)
- Gesundheitsprüfung mit Benutzerhinweis
- Fehlertoleranz (was meint das? msinn)
- Informationen über Updates von SmarthomeNG über das Backend und optional direktes Upgrade

# Plugins
- Rechteverwaltung auf User und Gruppenbasis für externen Zugriff (siehe Kern)
- Geofency http://www.geofency.com/
- Owntracks
- yr yr.no 
- Deutsche Bahn - Abfahrtszeiten für eine gegebene Verbindung
- Systemüberweachung (z.B. https://nicolargo.github.io/glances/)
- Raspberry GPIO Plugin (in development)
- Z-Wave
- ZigBee
- FS20
- wetter.at

## Änderungen im Kern
- Datenbankschnittstelle optional mit MySQL/MariaSQL oder SQLite (in Entwicklung) -> ist in v1.3 enthalten
- Log-level während der Laufzeit änderbar (--> Backend-Plugin)
- Items während der Laufzeit ändern, neu erstellen oder löschen
- Logiken während der Laufzeit ändern, neu erstellen oder löschen -> ist in v1.3 in Teilen enthalten (ändern & neu starten)

## Änderungen in Plugins
- Aktualisierung des Plugins für Autogenerierung der smartVISU Seiten auf 2.9 der SmartVISU (hat sich die SST auf smartVISU Seite geändert? msinn)

## Documentation
- Code Dokumentation für den Kern und die PLugins mit SPHINX: http://www.sphinx-doc.org/en/stable/index.html
- Eigene Homepage für SmarthomeNG