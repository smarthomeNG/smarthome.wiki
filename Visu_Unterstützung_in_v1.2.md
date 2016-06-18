# Visu Unterstützung in Release 1.2

**Diese Seite (im entstehen begriffen) soll die Unterstützung für Visualisierungen im Release 1.2 von smarthomeNG beschreiben.**

## Überblick

Im Release 1.2 wurde die Unterstützung für die smartVISU weiterentwickelt. Dabei wurde das visu Plugin durch zwei neue Plugins ersetzt. 

- Das erste Plugin (visu_websocket) implementiert das Websocket Protokoll über das smartVISU mit smarthomeNG kommunziert. 
- Das zweite Plugin (visu_smartvisu) implementiert die aus den bisherigen Releases bekannte Möglichkeit zur automatischen Generierung von smartVISU Seiten. Diese Funktion wurde stark erweitert. Weiterhin ermöglicht dieses Plugin die Installation von Widgets in die smartVISU, die die Entwickler von smarthomeNG Plugins geschrieben und ihren Plugins beigefügt haben.

## Änderungen in der Konfiguration im Release 1.2 von smarthomeNG

Bisher wurde die Visualisierungsunterstützung in der Datei ``/etc/plugin.conf`` folgendermaßen konfiguriert:

```
[visu]
    class_name = WebSocket
    class_path = plugins.visu
#    ip = 0.0.0.0
#    port = 2424
    smartvisu_dir = /var/www/smartvisu
#    acl = rw
```