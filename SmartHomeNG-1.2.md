# Anpassungen des aktuell in **Release-1.2** befindlichen Release Candidate Stands

## Neue CORE Features
* Erweitertes Logging (Konfiguration via etc/logging.yaml)
* Neue env.location Itemwerte: 
 * env.location.sunrise.azimut.degrees
 * env.location.sunrise.azimut.radians
 * env.location.sunrise.elevation.degrees
 * env.location.sunrise.elevation.radians
 * env.location.sunset.azimut.degrees
 * env.location.sunset.azimut.radians
 * env.location.sunset.elevation.degrees
 * env.location.sunset.elevation.radians
 * env.location.sun_position.azimut.degrees
 * env.location.sun_position.azimut.radians
 * env.location.sun_position.elevation.degrees
 * env.location.sun_position.elevation.radians
* SmartPlugin
 * Grundlegende Prüfungen / Konvertierungen von Pluginattributen  und Werten auf Datentypen via Utils.py nun direkt im Plugin verfügbar
 * Versionsnummern für SmartPlugins (Attribut PLUGIN_VERSION beim SmartPlugin mandatory)
 * Multiinstanzfähigkeit von Plugins (instance Attribut in etc/plugin.conf, Binding von Items mit item@\<instance_name\> (Attribut ALLOW_MULTIINSTANCE=False|True mandatory)
* Unit-Tests für bestimmte CORE Libs

## Entfallene CORE Bestandteile

## Neue Plugins
* [[backend: Mini Webanwendungen zur Anzeige von Informationen zum System und SmartHomeNG Backend-Daten|https://github.com/smarthomeNG/smarthome/blob/develop/plugins/backend/README.md]]
* [[avm: Ansteuerung von AVM FRITZ!Boxen, WLAN-Repeatern, DECT Steckdosen, etc.|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/avm]]
* [[tankerkoenig: Benzinpreise|tankerkoenig]]
* [[simulation: Aufnahme und Abspielen von Aktionsreihenfolgen|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/simulation]]
* [[enigma2: Plugin zur Einbindung von Enigma2 kompatiblen Sat-Receivern mit openwebif|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/enigma2]]
* [[Auftrennung des VISU Plugins in zwei Plugins|https://github.com/smarthomeNG/smarthome/wiki/Visu_Unterstützung_in_v1.2]]
* visu_websocket und visu_smartvisu [Erweiterung der automatischen Seitengenerierung für smartVISU](https://github.com/smarthomeNG/smarthome/wiki/Visu_smartvisu_autogen_in_v1.2)

## Entfallene Plugins

* fritzbox - wird inhaltlich durch das erheblich leistungsfähigere avm Plugin ersetzt

***

# Todo für Doku
* Pluginentwicklung mit SmartPlugin
* Nutzung der Multiinstanzfähigkeit (Plugin- / Itemanpassungen)

# Für Release 1.3 geplante Features

## Anpassungen des aktuell in DEV befindlich (Pre-)Release Stands

### Ein Blick in die weitere Zukunft.

* Lange Zeilen in Config Dateien (item.conf, plugin.conf) durch Multiline Unterstützung lesbarer/handhabbared machen. (bereits im Dev Zweig)
* Relative Adressierung von Items in Config Dateien (bereits im Dev Zweig)
* Wunderground Unterstützung als Plugin

geplant sind weiter:
* database Plugin zur Unterstützung anderer Datenbank Engines als sqlite
* Erweiterungen am Backend Plugin

