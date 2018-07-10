Auf dieser Seite sollen Ideen für zukünftige Releases und Features von SmartHomeNG gesammelt werden.

# Weiterentwicklung im Kern
- dpt3 dimmen
- Rechteverwaltung auf User und Gruppenbasis für externen Zugriff
- Generisches REST API um andere Visu oder zusätzliche Programme einbinden zu können
- Mehrere Instanzen
- Item Schablonen (Templates) für Plugins (was ist dafür im Core zu tun? msinn)
- Multihost Modus (was auch immer das genau heißt?)
- Gesundheitsprüfung mit Benutzerhinweis
- Fehlertoleranz (was meint das? msinn)
- Informationen über Updates von SmarthomeNG über das Backend und optional direktes Upgrade
- Item Attribut **autotimer**: eval Ausdrücker ermöglichen - Beispiel: autotimer: 5m = True if not sh.Zentral.Praesenz.age() > 299 else False

# Plugins
- Rechteverwaltung auf User und Gruppenbasis für externen Zugriff (siehe Kern)
- Geofency http://www.geofency.com/
- Owntracks
- yr yr.no 
- Deutsche Bahn - Abfahrtszeiten für eine gegebene Verbindung
- Systemüberwachung (z.B. https://nicolargo.github.io/glances/)
- Raspberry GPIO Plugin (in development)
- Z-Wave
- ZigBee
- FS20
- wetter.at

## Änderungen im Kern
- Log-level während der Laufzeit änderbar (--> Backend-Plugin)
- Items während der Laufzeit ändern, neu erstellen oder löschen

## Änderungen in Plugins
- Aktualisierung des Plugins für Autogenerierung der smartVISU Seiten auf 2.9 der SmartVISU (hat sich die SST auf smartVISU Seite geändert? msinn)

## Documentation
- ...