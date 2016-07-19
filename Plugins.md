# Plugins
Das Grundsystem von SmartHomeNG kann durch den Einsatz von Plugins erweitert werden. Ein Plugin ist ein Zusatzmodul in einem Unterverzeichnis unterhalb von **plugins**. Um SmartHomeNG zu erweitern muß ein Eintrag für das gewünschte in der Datei **etc/plugin.conf** erstellt werden. Für das oft benutzte KNX-Plugin sieht das z.B. so aus:

```
[knx]
   class_name = KNX
   class_path = plugins.knx
#  host = 127.0.0.1
#  port = 6720
   send_time = 600 # update date/time every 600 seconds, default none
   time_ga = 8/0/0
   date_ga = 8/0/1
```

Dabei ist class_name immer der Klassenname und class_path immer der Pfad vom SmartHomeNG Basisverzeichnis zum Plugin.
Die weiteren Einträge oben sind optional und ähnlich den Attributen bei den Items zu sehen. Sie werden benutzt um dem Plugin Voreinstellungen beim Laden mitzugeben. Eine **#** wirkt wie auch bei den Konfigurationsdateien der Items als Kommentar.

| Plugin Name    | Funktion                                          | Maintainer / Autor  |  
|  ------- |-----------------------------	| :---------------: |  
| apcups  |   -             | ?           |  
| artnet  |                | ?           |  
| asterisk  |                | ?           |  
| avm  |                | psilo909           |  
| backend  |                | psilo909, msinn        |  
| boxcar  |                | ?           |  
| [[cli|CLI Plugin]]  |  Command Line Interface für SmarthomeNG    | ?           |  
| comfoair  |                | ?           |  
| database  | Database plugin (release 1.3 und neuer)            | Foxi352           |  
| datalog  |                | ?           |  
| dlms  |                | ?           |  
| dmx  |                | ?           |  
| drexelundweiss  |                | ?           |  
| [[dwd|https://github.com/smarthomeNG/smarthome/tree/master/plugins/dwd]]  | Anbindung des FTP Servers des Deutschen Wetterdienstes    | ?           |  
| easymeter  |                | ?           |  
| ebus  |                | ?           |  
| ecmd  |                | ?           |  
| elro  |                | ?           |  
| enigma2  |                | psilo909           |  
| enocean  |                | ?           |  
| [[eta_pu|https://github.com/smarthomeNG/smarthome/tree/master/plugins/eta_pu]]  | Anbindung der REST-Schnittstelle von ETA Heizungen   | ?           |
| (fritzbox)  | Anbindung der Fritzbox (legacy, ersetzt durch AVM Plugin)   | -           |  
| [[hue|https://github.com/smarthomeNG/smarthome/blob/develop/plugins/hue/README.md]]  | Anbindung einer oder mehrerer Philips HUE Bridges   | mworion           |  
| iaqstick  |                | ?           |  
| ical  |                | ?           |  
| jointspace  |                | ?           |  
| katrein  |                | ?           |  
| [[knx|https://github.com/smarthomeNG/smarthome/tree/master/plugins/knx]]  | Anbindung von KNX Bussystemen via EIBD/KNXD    | ?           |  
| kostal  |                | ?           |  
| logo  |                | ?           |  
| luxtronic2  |                | ?           |  
| [[mail|https://github.com/smarthomeNG/smarthome/tree/master/plugins/mail]]  | Integration von E-Mail-Accounts   | ?           |  
| memlog  |                | ?           |  
| milight  |                | ?           |  
| mlgw  |                | ?           |  
| modbus  |                | ?           |  
| mpd  |                | ?           |  
| mqtt  |                | ?           |  
| netio230b  |                | ?           |  
| network  |                | ?           |  
| nma  |                | ?           |  
| onewire  |                | ?           |  
| OpenEnergyMonitor  |                | ?           |  
| operationlog  |                | ?           |  
| pluggit  |                | ?           |  
| prowl  |                | ?           |  
| pushbullet  |                | ?           |  
| raumfeld  |                | ?           |  
| roomba  |                | ?           |  
| rrd  |                | ?           |  
| rtr  |                | ?           |  
| russound  |                | ?           |  
| simulation  |                | ?           |  
| skeleton  | Vorlage zur Erstellung neuer Plugins   | ?           |  
| sma  |                | ?           |  
| [[smarttv|https://github.com/smarthomeNG/smarthome/tree/master/plugins/smarttv]]  | Anbdindung (Remote Control) von SmartTV Geräten    | ?           |  
| smawb  |                | ?           |  
| sml  |                | ?           |  
| snom  |                | ?           |  
| solarlog  |                | ?           |  
| sonos  |                | ?           |  
| speech  |                | ?           |  
| [[sqlite|https://github.com/smarthomeNG/smarthome/tree/master/plugins/sqlite]]| Integration einer SQLite Datenbank - kompatibel mit SmartVisu 2.7   | ?           |  
| [[sqlite_visu2_8| Integration einer SQLite Datenbank - zu verwenden für SmartVisu 2.8  | ?           |  
| squeezebox  |                | ?           |  
| tellstick  |                | ?           |  
| uzsu  |                | ?           |  
| visu  | (bis smarthomeNG v1.1)   | ?           |  
| [[visu_smartvisu|Visu_Unterstützung_in_v1.2]]  | smartVISU Unterstützung: Autogenerierung von Seiten, Widget Handling, ab dem kommenden Release SmartHomeNG v1.2  | ?           |  
| [[visu_websocket|Visu_Unterstützung_in_v1.2]]  | Websocket Protokoll für Visus (smartVISU, etc., ab dem kommenden Release SmartHomeNG v1.2  | ?           |  
| volkszähler  |                | ?           |  
| vr100  |                | ?           |  
| [[wettercom|https://github.com/smarthomeNG/smarthome/tree/master/plugins/wettercom]]  | Integration von Wetter.COM   | ?           |  
| whatsapp  |                | ?           |  
| wol  | Wake on LAN     | cstrassburg           |  
| wunderground  |  ab Release 1.3              | msinn           |  
| xbmc  |                | ?           |  
| xmpp  |                | ?           |  

Hinweise zu der Liste:

- Es ist nicht bei allen Plugins bekannt, ob sie aktuell funktionsfähig sind. Das gilt für Plugins mit nicht bekanntem Maintainer.
- Wenn unbekannt ist, ob das jeweilige Plugin aktuell maintained wird ist in der Spalte ein '?' angegeben, evtl. gefolgt von der Angabe des ursprünglichen Autors.


## SmartHomeNG Plugins in Release 1.2 (coming soon) ##
* [[avm: Ansteuerung von AVM FRITZ!Boxen, WLAN-Repeatern, DECT Steckdosen, etc.|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/backend]]
* [[backend: Mini Webanwendungen zur Anzeige von Informationen zum System und SmartHomeNG Backend-Daten|https://github.com/smarthomeNG/smarthome/blob/develop/plugins/backend/README.md]]
* [[enigma2: Plugin zur Einbindung von Enigma2 kompatiblen Sat-Receivern mit openwebif|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/enigma2]]
* [[mlgw - Bang & Olufsen Masterlink Gateway|https://github.com/smarthomeNG/smarthome/blob/develop/plugins/mlgw/README.md]]
* [[simulation: Aufnahme und Abspielen von Aktionsreihenfolgen|https://github.com/smarthomeNG/smarthome/tree/develop/plugins/simulation]]
* [[tankerkoenig: Benzinpreise|tankerkoenig]]
* [[visu_websocket|Visu_Unterstützung_in_v1.2]] (ab dem kommenden Release SmartHomeNG v1.2)
* [[visu_smartvisu|Visu_Unterstützung_in_v1.2]] (ab dem kommenden Release SmartHomeNG v1.2)


## Plugins outside of the repository ##
* vdr   [github repository](https://github.com/mworion/vdr)
* Twitter   [github repository](https://github.com/pfischi/shTwitter)
* Sonos   [github repository](https://github.com/pfischi/shSonos)


## Plugins outside of the repository (still in BETA) ##
* denon    [github repository](https://github.com/mworion/denon)   (for DENON AVR)
* [NibeUplink](https://github.com/SgtSeppel/nibeuplink)
* [influxdata](https://github.com/rthill/influxdata)


## Weather 
* [[DWD|DWD]]
* [[Weather-Underground|Weather-Underground-(wunderground)]]