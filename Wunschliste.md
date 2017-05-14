Auf dieser Seite sollen Ideen für zukünftige Releases und Features von SmartHomeNG gesammelt werden.

# Weiterentwicklung im Kern
- dpt3 dimmen
- Rechteverwaltung auf User und Gruppenbasis für externen Zugriff
- Generisches REST API um andere Visu oder zusätzliche Programme einbinden zu können
- Mehrere Instanzen
- Unterstützung für Items die über mehrere Zeilen hinweg definiert werden (für bessere Lesbarkeit)
- Unterstützung von YAML als Konfigurationsformat
- Relative Pfadangaben für Items
- Item Schablonen (Templates) für Plugins
- Multihost Modus (was auch immer das genau heißt?)
- Gesundheitsprüfung mit Benutzerhinweis
- Fehlertoleranz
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
- Datenbankschnittstelle optional mit MySQL/MariaSQL oder SQLite (in Entwicklung)
- Log-level während der Laufzeit änderbar (--> Backend-Plugin)
- Items während der Laufzeit ändern, neu erstellen oder löschen
- Logiken während der Laufzeit ändern, neu erstellen oder löschen

## Änderungen in Plugins
- Aktualisierung des Plugins für Autogenerierung der smartVISU Seiten auf 2.9 der SmartVISU

## Documentation
- Code Dokumentation für den Kern und die PLugins mit SPHINX: http://www.sphinx-doc.org/en/stable/index.html
- Eigene Homepage für SmarthomeNG