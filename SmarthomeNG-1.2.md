# Anpassungen des aktuell in DEV befindlich (Pre-)Release Stands

## Neue CORE Features
* Erweitertes Logging (Konfiguration via etc/logging.yaml)
* SmartPlugin
 * Grundlegende Prüfungen / Konvertierungen von Pluginattributen  und Werten auf Datentypen via Utils.py nun direkt im Plugin verfügbar
 * Versionsnummern für SmartPlugins (Attribut PLUGIN_VERSION beim SmartPlugin mandatory)
 * Multiinstanzfähigkeit von Plugins (instance Attribut in etc/plugin.conf, Binding von Items mit item@\<instance_name\> (Attribut ALLOW_MULTIINSTANCE=False|True mandatory)

## Entfallene CORE Bestandteile

## Neue Plugins
* [[backend: Mini Webanwendungen zur Anzeige von Informationen zum System und SmartHomePY Backend-Daten|https://github.com/smarthomeNG/smarthome/blob/develop/plugins/backend/README.md]]
* [[avm: Ansteuerung von AVM FRITZ!Boxen, WLAN-Repeatern, DECT Steckdosen, etc.|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/backend]]
* [[tankerkoenig: Benzinpreise|tankerkoenig]]
* [[simulation: Aufnahme und Abspielen von Aktionsreihenfolgen|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/simulation]]
* [[enigma2: Plugin zur Einbindung von Enigma2 kompatiblen Sat-Receivern mit openwebif|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/enigma2]]

## Entfallene Plugins


***


# Todo für Doku
* Pluginentwicklung mit SmartPlugin
* Nutzung der Multiinstanzfähigkeit (Plugin- / Itemanpassungen)
* Wie konfiguriere ich Logging?

# zu klären, ob Ausbau sinnvoll:
* env.core.update
* env.core.upgrade 
* altes Fritzbox-Plugin