# Visu Unterstützung in Release 1.2

**Diese Seite (im entstehen begriffen) soll die Unterstützung für Visualisierungen im Release 1.2 von smarthomeNG beschreiben.**

## Überblick

Im Release 1.2 wurde die Unterstützung für die smartVISU weiterentwickelt. Dabei wurde das visu Plugin durch zwei neue Plugins ersetzt. 

- Das erste Plugin (**``visu_websocket``**) implementiert das Websocket Protokoll über das smartVISU mit smarthomeNG kommunziert. 
- Das zweite Plugin (**``visu_smartvisu``**) implementiert die aus den bisherigen Releases bekannte Möglichkeit zur automatischen Generierung von smartVISU Seiten. Diese Funktion wurde stark erweitert. Weiterhin ermöglicht dieses Plugin die Installation von Widgets in die smartVISU, die die Entwickler von smarthomeNG Plugins geschrieben und ihren Plugins beigefügt haben.

Das smartVISU Plugin implementiert:

- eine erweiterte Möglichkeit zum [automatischen Generieren von smartVISU Seiten](https://github.com/smarthomeNG/smarthome/wiki/Visu_smartvisu_autogen_in_v1.2)
- die Fähigkeit zur [Widget Installation in die smartVISU](https://github.com/smarthomeNG/smarthome/wiki/visu_smartvisu_widget_handling_in_v1.2), die es Plugin Entwicklern ermöglicht, mit ihrem  Plugin smartVISU Widgets auszuliefern.


## Änderungen in der Konfiguration im Release 1.2 von smarthomeNG

In den bisherigen Releases von smarthome bzw. smarthomeNG wurde die Visualisierungsunterstützung in der Datei ``/etc/plugin.conf`` folgendermaßen konfiguriert:

```
[visu]
    class_name = WebSocket
    class_path = plugins.visu
#    ip = 0.0.0.0
#    port = 2424
    smartvisu_dir = /var/www/smartvisu
#    acl = rw
```

Im Release 1.2 sind für die vollständige smartVISU Unterstützung zwei Plugins an Stelle des bisherigen visu Plugins zu konfigurieren.

```
[websocket]
    class_name = WebSocket
    class_path = plugins.visu_websocket
#    ip = 0.0.0.0
#    port = 2424
#    tls = no
#    wsproto = 4
    acl = rw

[smartvisu]
    class_name = SmartVisu
    class_path = plugins.visu_smartvisu
    smartvisu_dir = /var/www/smartvisu
#    generate_pages = True
#    handle_widgets = True
#    overwrite_templates = Yes
#    visu_style = blk
```

Für die vollständige Dokumentation der Parameter 
- für das **``visu_websocket``** Plugin bitte in der [README des Plugins](https://github.com/smarthomeNG/smarthome/blob/develop/plugins/visu_websocket/README.md) nachlesen.

- für das **``visu_smartvisu``** Plugin bitte in der [README des Plugins](https://github.com/smarthomeNG/smarthome/blob/develop/plugins/visu_smartvisu/README.md) nachlesen.

Falls die Funktionalitäten zur automatischen Generierung von smartVISU Seiten und zur Installation von Widgets in die smartVISU nicht benötigt werden, ist es hinreichend das Plugin **``visu_websocket``** zu konfigurieren.

## Weitere Informationen

Die Möglichkeiten der automatischen Generierung von smartVISU Seiten werden auf der Seite [Visu: smartVISU Autogeneration](https://github.com/smarthomeNG/smarthome/wiki/Visu_smartvisu_autogen_in_v1.2) aufgezeigt.

Das smartVISU Widget Handling wird auf der Seite [smartVISU Widget-Handling in Release 1.2](https://github.com/smarthomeNG/smarthome/wiki/visu_smartvisu_widget_handling_in_v1.2) erläutert.