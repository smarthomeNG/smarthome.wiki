# Plugins
Das Grundsystem von SmartHomeNG kann durch den Einsatz von Plugins erweitert werden. Ein Plugin ist ein Zusatzmodul in einem Unterverzeichnis unterhalb von **plugins**. Um ein Plugin in SmartHomeNG zu verwenden (eine Instanz des Plugins zu laden) muß eine Sektion für das gewünschte Plugin in der Datei **etc/plugin.conf** erstellt werden. 

Für das oft benutzte KNX-Plugin sieht das z.B. so aus:

```
# etc/plugin.conf
[knx]
   class_name = KNX
   class_path = plugins.knx
#  host = 127.0.0.1
#  port = 6720
   send_time = 600 # update date/time every 600 seconds, default none
   time_ga = 8/0/0
   date_ga = 8/0/1
```

bzw. im neuen Format:
```yaml
# etc/plugin.yaml
knx:
    class_name: KNX
    class_path: plugins.knx
#    host: 127.0.0.1
#    port: 6720
    send_time: 600    # update date/time every 600 seconds, default none
    time_ga: 8/0/0
    date_ga: 8/0/1

```

Dabei kann der Name der **Plugin-Instanz** (Name der Sektion in eckigen Klammern) frei gewählt werden. Es muss nur darauf geachtet werden, dass er eindeutig ist, also nur einmal vorkommt. Der name der Instanz sollte auch so gewählt werden, dass es zu keiner Namensgleichheit mit Top-Level Items kommt.

Die Parameter/Attribute **class_name** und **class_path** müssen angegeben werden. Dabei ist **class_name** immer der Python Klassenname und **class_path** immer der Pfad vom SmartHomeNG Basisverzeichnis zum Plugin. Diese beiden Einträge müssen exakt so übernommen werden, wie sie in der README.md Datei des jeweiligen Plugins beschrieben sind.

Die weiteren Einträge sind Plugin spezifisch. Welche Parameter/Attribute ein Plugin kennt ist auch der README.md des Plugins zu entnehmen. Je nach Plugin können sie verpflichtend oder optional sein. Im obigen Beispiel sind sie alle optional. Diese Parameter/Attribute werden beim Start von SmartHomeNG an das Plugin übergeben.

Ein **#** wirkt wie auch bei den Konfigurationsdateien der Items als Beginn eines Kommentars.

## Liste der Plugins

In der folgenden Liste verlinkt der Plugin Name auf die entsprechende README Datei des Plugins (English). Soweit vorhanden, verlinkt die Beschreibung des Plugins auf eine entsprechende Wiki Seite (vorwiegend Deutsch).

Plugins, deren Name in Klammern steht, sind im aktuellen Release (MASTER-Branch) noch nicht enthalten. Sie werden in kommenden Releases enthalten sein und stehen im Moment **nur Beta-Testern** zur Verfügung, die nicht das offizielle Release (MASTER-Branch) nutzen. Diese Plugins sind häufig nicht kompatibel mit älteren SmartHomeNG Versionen als bei dem Plugin angegeben.

| Plugin Name<sup>1, 2, 3</sup>    | Beschreibung / Funktion<sup>4</sup>      | Maintainer (orig. Autor)<sup>5, 6</sup>  |  Tester |
|  ------------- |-----------------------------	| :-------------------------: |  :-------------------------: |  
| [[(alexa)|https://github.com/smarthomeNG/plugins/blob/develop/alexa/README.md]] ```SP``` | Plugin zur Ansteuerung von SmartHomeNG via Amazon Echo / Alexa, ***Ab SmartHomeNG v1.3***  | [[hotzen|https://knx-user-forum.de/forum/supportforen/smarthome-py/1021150-amazon-alexa-plugin]]        | psilo909 |  
| [[apcups|https://github.com/smarthomeNG/plugins/blob/master/apcups/README.md]]  | Unterstützung für smartUPS Geräte der Firma APC   | cmalo           | Sandman60  |  
| [[artnet|https://github.com/smarthomeNG/plugins/blob/master/artnet]]  | Ansteuerung der meisten USB DMX Adapter   | mode2k    | ohinckel |  
| [[asterisk|https://github.com/smarthomeNG/plugins/blob/master/asterisk]]  | Ansteuerung einer Asterisk Telefonanlage  | ? (mknx)   |   |  
| [[avm|https://github.com/smarthomeNG/plugins/blob/master/avm]] ```SP``` ```MI``` | Ansteuerung von AVM FRITZ!Boxen, WLAN-Repeatern, DECT Steckdosen, etc., ***seit SmartHomeNG v1.2***  | [[psilo909|https://knx-user-forum.de/forum/supportforen/smarthome-py/934835-avm-plugin]]           | Sandman60, cmalo  |  
| [[backend|https://github.com/smarthomeNG/plugins/blob/master/backend/README.md]] ```SP``` | Web Interface zur Anzeige von Informationen zum System und SmartHomeNG Backend-Daten, ***seit SmartHomeNG v1.2***  | [[psilo909, msinn, bmxp, cmalo|https://knx-user-forum.de/forum/supportforen/smarthome-py/959964-support-thread-für-das-backend-plugin]]        | Sandman60  |  
| [[boxcar|https://github.com/smarthomeNG/plugins/blob/master/boxcar/README.md]]  | Boxcar Notification Service  | mode2k   |   |  
| [[(buderus)|https://github.com/smarthomeNG/plugins/blob/develop/buderus/README.md]]  | Steuerung von Buderus Heizkesseln über ein Logamatic web KM200 Modul (noch in der Entwicklung), ***ab SmartHomeNG v1.3***    | rthill   |   |  
| [[cli|https://github.com/smarthomeNG/plugins/blob/master/cli]]  | [[ Command Line Interface für SmartHomeNG|CLI Plugin]]   | cmalo (mknx)  | onkelandy, Sandman60, ohinckel  |  
| [[comfoair|https://github.com/smarthomeNG/plugins/blob/master/comfoair]]  | [Unterstützung für Zehnder ComfoAir 350 & 500 KWL](https://github.com/smarthomeNG/smarthome/wiki/Comfoair-Plugin)  | [[? (SvStefan)|https://knx-user-forum.de/forum/supportforen/smarthome-py/31291-neues-plugin-comfoair-kwl-wohnraumlüftung-zehnder-paul-wernig]] | ohinckel |  
| [[(dashbutton)|https://github.com/smarthomeNG/plugins/blob/develop/dashbutton/README.md]] ```SP``` | Amazon Dashbutton plugin, ***ab SmartHomeNG v1.3***    | [[pfischi|https://knx-user-forum.de/forum/supportforen/smarthome-py/1005266-plugin-amazon-dashbutton]] |  psilo909 |
| [[(database)|https://github.com/smarthomeNG/plugins/blob/develop/database/README.md]] ```SP``` ```MI``` | Database plugin, ***ab SmartHomeNG v1.3***    | ohinckel         | psilo909, onkelandy, brandst |  
| [[datalog|https://github.com/smarthomeNG/plugins/blob/master/datalog/README.md]]  | Loggen von Daten in ein anderes Logfile als das Standard Log  | ohinckel  |  |  
| [[dlms|https://github.com/smarthomeNG/plugins/blob/master/dlms/README.md]]  | Unterstützung für Smartmeters, welche die DLMS (Device Language Message Specification, IEC 62056-21) nutzen    | (JuMi2006)           |   |  
| [[dmx|https://github.com/smarthomeNG/plugins/blob/master/dmx/README.md]]  | Unterstützt die DMX Interfaces NanoDMX und DMXking (RS-232)     | ? (mknx)     |   |  
| [[drexelundweiss|https://github.com/smarthomeNG/plugins/blob/master/drexelundweiss/README.md]] ```SP```  | Unterstützt Drexel & Weiss USB Devices        | [[?|https://knx-user-forum.de/forum/supportforen/smarthome-py/34582-drexel-weiss-plugin]]           | onkelandy, brandst |  
| [[dwd|https://github.com/smarthomeNG/plugins/blob/master/dwd]] ```SP``` | [[Anbindung des FTP Servers des Deutschen Wetterdienstes|https://github.com/smarthomeNG/smarthome/wiki/DWD]]    | [[psilo909|https://knx-user-forum.de/forum/supportforen/smarthome-py/34390-dwd-plugin]] | cmalo  |  
| [[easymeter|https://github.com/smarthomeNG/plugins/blob/master/easymeter/README.md]]  | Easymeter Q3D Unterstützung   | ?           |   |  
| [[ebus|https://github.com/smarthomeNG/plugins/blob/master/ebus/README.md]]  | Unterstützt eBus Heizungen (Vailant, Wolf, Kromschroeder)   | ?           | Sandman60  |  
| [[ecmd|https://github.com/smarthomeNG/plugins/blob/master/ecmd/README.md]]  | Anbindung eines AVRMicrocontrollers. Das Protokoll gibt Zugriff auf 1wire Sensoren DS1820   | ? (Dirk Wallmeier)  |   |  
| [[elro|https://github.com/smarthomeNG/plugins/blob/master/elro/README.md]]  | Unterstützt elro-basierter Remote-Control-Switches  | ? (Brootux)   |   |  
| [[enigma2|https://github.com/smarthomeNG/plugins/blob/master/enigma2]] ```SP``` ```MI``` | Plugin zur Einbindung von Enigma2 kompatiblen Sat-Receivern mit openwebif, ***seit SmartHome v1.2***  | [[psilo909|https://knx-user-forum.de/forum/supportforen/smarthome-py/943871-enigma2-plugin]]  |  Sandman60, cmalo |  
| [[enocean|https://github.com/smarthomeNG/plugins/blob/master/enocean/README.md]]  | Enocean Unterstützung     | ? (Robert Budde / aschwith)   |   |  
| [[eta_pu|https://github.com/smarthomeNG/plugins/blob/master/eta_pu]] ```SP``` | Anbindung der REST-Schnittstelle von ETA Heizungen   | ? (Brootux)   | psilo909, ? |  
| [[(gpio) |https://github.com/smarthomeNG/plugins/blob/develop/gpio/README.md]] ```SP```  | GPIO Unterstützung für Rasberry Pi, ***ab SmartHomeNG v1.3***    | onkelandy   | cmalo |  
| [[(harmony)|https://github.com/smarthomeNG/plugins/blob/develop/harmony/README.md]] ```SP``` | Harmony Hub plugin, ***ab SmartHomeNG v1.3***    | [[pfischi|https://knx-user-forum.de/forum/supportforen/smarthome-py/1046500-harmony-hub-plugin]] |   |
| [[homematic|https://github.com/smarthomeNG/plugins/blob/master/buderus/README.md]]  | Steuerung von Buderus Heizkesseln über ein Logamatic web KM200 Modul (noch in der Entwicklung), ***seit SmartHomeNG v1.2***    | rthill    |  
| [[(helios)|https://github.com/Tom-Bom-badil/helios/blob/master/README.md]] ```SP``` | [[Helios EC x00 Pro / Vallox SE KWL Plugin (Modellserien bis 2014)|https://github.com/Tom-Bom-badil/helios/wiki]]    | [[mtiews / Tom-Bom-badil|https://knx-user-forum.de/forum/supportforen/smarthome-py/40092-erweiterung-helios-vallox-plugin]] |      |  
| [[hue|https://github.com/smarthomeNG/plugins/blob/master/hue/README.md]]  | Anbindung einer oder mehrerer Philips HUE Bridges   | [[mworion|https://knx-user-forum.de/forum/supportforen/smarthome-py/41379-philips-hue-plugin-neu-v1-0-released]]   | Sandman60  |  
| [[iaqstick|https://github.com/smarthomeNG/plugins/blob/master/iaqstick/README.md]]  | Unterstützung für Applied Sensor iAQ Stick und Voltcraft CO-20    | ? (Robert Budde ) |   |  
| [[ical|https://github.com/smarthomeNG/plugins/blob/master/ical/README.md]]  | Ermöglicht die Verwendung von Kalendern (ICS) | cmalo (mknx)     | ohinckel |  
| [[(influxdata)|https://github.com/smarthomeNG/plugins/blob/develop/influxdata/README.md]] ```SP``` | [[Ermöglicht Speicherung von Daten in InfluxData TSDB z.B. zur Erzeugung von Graphen mit Grafana oder Chronograf|Installation-InfluxDB,-Grafana-und-Plugin]] | rthill     | brandst |  
| [[intercom_2n|https://github.com/smarthomeNG/plugins/tree/develop/intercom_2n]] | Integration von 2N SIP-Türsprechanlagen | [[pfischi|https://knx-user-forum.de/forum/supportforen/smarthome-py/1030539-plugin-2n-intercom]] |
| [[jointspace|https://github.com/smarthomeNG/plugins/blob/master/jointspace/README.md]]  | Unterstützung für Philips 37PFL9604H/12 TV. Sollte mit allen Philips TVs ab 2010 funktionieren  | Foxi352  |  
| [[kathrein|https://github.com/smarthomeNG/plugins/blob/master/kathrein/README.md]]  | Kathrein Receiver  | ? (Johannes Mayr)  |   |  
| [[knx|https://github.com/smarthomeNG/plugins/blob/master/knx/README.md]]  | Anbindung von KNX Bussystemen via EIBD/KNXD    | cmalo           |  psilo909, onkelandy, Sandman60, brandst |  
| [[kostal|https://github.com/smarthomeNG/plugins/blob/master/kostal/README.md]]  | Anbindung eines KOSTAL-Wechselrichters | ohinckel     |  ohinckel  |  
| [[logo|https://github.com/smarthomeNG/plugins/blob/master/logo/README.md]]  | Ansteuerung einer Siemens LOGO PLC  | ?           |   |  
| [[luxtronic2|https://github.com/smarthomeNG/plugins/blob/master/luxtronic2/README.md]]  | Integration von Systemen die eine Luxtronic-Steuerung haben (z.B Heizungen)  | ? (2ndsky) | ohinckel  |  
| [[mail|https://github.com/smarthomeNG/plugins/blob/master/mail]] (```SP```) | Integration von E-Mail-Accounts   | cmalo (mknx)  |  psilo909, onkelandy, Sandman60 |
| [[memlog|https://github.com/smarthomeNG/plugins/blob/master/memlog/README.md]]  | Speicher Logeinträge im Speicher zur Anzeige in der VISU | ohinckel    | cmalo  |  
| [[milight|https://github.com/smarthomeNG/plugins/blob/master/milight/README.md]]  | Unterstützung von MiLight Leuchtmitteln  | ? (Stephan Schaade) |   |  
| [[mlgw|https://github.com/smarthomeNG/plugins/blob/master/mlgw/README.md]] ```SP``` | Bang & Olufsen Masterlink Gateway, ***seit SmartHomeNG v1.2***   | msinn   |   |  
| modbus  | KEINE README VORHANDEN  | ? (Robert Budde) |   |  
| [[mpd|https://github.com/smarthomeNG/plugins/blob/master/mpd/README.md]]  | Music Player Deamon (MPD) Unterstützung  | ? (mknx) |   |  
| [[mqtt|https://github.com/smarthomeNG/plugins/blob/master/mqtt/README.md]]  | Unterstützung für das MQTT protokoll | cmalo           |   |  
| [[netio230b|https://github.com/smarthomeNG/plugins/blob/master/netio230b/README.md]]  | Unterstützt KOUKAAM NETIO230B Hardware, eine über Ethernet schaltbare 4-fach-Steckdose | ?           |   |  
| [[network|https://github.com/smarthomeNG/plugins/blob/master/network/README.md]] (```SP```) | UDP und TCP Protokoll Unterstützung | cmalo (mknx)     | onkelandy, psilo909 |  
| [[nma|https://github.com/smarthomeNG/plugins/blob/master/nma/README.md]]  | Notify My Android Anbindung  | ?           |  
| [[nuki|https://github.com/smarthomeNG/plugins/blob/develop/nuki/README.md]] (```SP```) | Unterstützung fü Nuki Smart-Lock | [[fuppy, pfischi|https://knx-user-forum.de/forum/supportforen/smarthome-py/1052437-nuki-smartlock-plugin-support-thread]] |    |
| [[(odlinfo)|https://github.com/smarthomeNG/plugins/blob/develop/odlinfo]] ```SP``` | Anbindung der Datenschnittstelle des Bundesamts für Strahlenschutz, ***ab SmartHomeNG v1.3*** | [[psilo909|https://knx-user-forum.de/forum/supportforen/smarthome-py/986480-odlinfo-plugin-f%C3%BCr-strahlungsdaten]] |  Sandman60 |  
| [[onewire|https://github.com/smarthomeNG/plugins/blob/master/onewire/README.md]]  | 1-Wire Unterstützung über owserver  | cmalo (mknx) |   |  
| [[OpenEnergyMonitor|https://github.com/smarthomeNG/plugins/blob/master/OpenEnergyMonitor/README.md]]  | Upload von Werten zu einer OpenEnergyMonitor Instanz  | ? (ReneHezser) |  |   
| [[operationlog|https://github.com/smarthomeNG/plugins/blob/master/operationlog/README.md]]  | Implementierung seperater Logs    | ? (JanT112)  | Sandman60, onkelandy   |  
| [[(plex)|https://github.com/smarthomeNG/plugins/blob/develop/plex/README.md]] ```SP``` | Erlaubt das Senden von Notifications an Plex Clients (wie RasPlex), ***ab SmartHomeNG v1.3***     | rthill  |   |  
| [[pluggit|https://github.com/smarthomeNG/plugins/blob/master/pluggit/README.md]]  | Anbindung einer KWL Pluggit AP310 über das Modbus Protokoll | ? (Henning Behrend / ratzi82)  |   |  
| [[prowl|https://github.com/smarthomeNG/plugins/blob/master/prowl/README.md]]  | Prowl Unterstützung  | Foxi352 (mknx)  |  
| [[pushbullet|https://github.com/smarthomeNG/plugins/blob/master/pushbullet/README.md]] (```SP```) | Anbindung des Pushbullet Service   | ? (lbernau)   | onkelandy, psilo909, Sandman60  |  
| [[raumfeld|https://github.com/smarthomeNG/plugins/blob/master/raumfeld/README.md]]  | Prototyp einer einfachen Anbindung von Teufel Raumfeld   | ? (hholle)  |   |  
| [[(rcswitch)|https://github.com/smarthomeNG/plugins/blob/develop/rcswitch/README.md]] ```SP```  | Schalten von 433 MHz Funksteckdosen ***ab SmartHomeNG v1.3***  | [[dafra|https://knx-user-forum.de/forum/supportforen/smarthome-py/39094-logic-und-howto-f%C3%BCr-433mhz-steckdosen]]  |   |
| [[roomba|https://github.com/smarthomeNG/plugins/blob/master/roomba/README.md]]  | Anbindung von iRobot Roomba Staubsaugern   | ? (Mirko Hirsch)  | Sandman60  |  
| [[rrd|https://github.com/smarthomeNG/plugins/blob/master/rrd/README.md]]  | Unterstützung für RRD. Kann nicht zusammen mit dem sqlite Plugin genutzt werden.  | ? (mknx)  |   |  
| [[rtr|https://github.com/smarthomeNG/plugins/blob/master/rtr/README.md]] ```SP``` | Raum Temperatur Regler   | (TCr82) bmxp  |   |  
| [[russound|https://github.com/smarthomeNG/plugins/blob/master/russound/README.md]]  | Anbindung von Russound Audio Geräten | ?           |   |  
| [[simulation|https://github.com/smarthomeNG/plugins/blob/master/simulation/README.md]] ```SP``` | Aufnahme und Abspielen von Aktionsreihenfolgen, ***seit SmartHomeNG v1.2***  | ggf. cmalo (?)           |  psilo909, Sandman60, cmalo |  
| skeleton  | [[Vorlage zur Erstellung neuer Plugins|https://github.com/smarthomeNG/smarthome/wiki/Write-a-plugin-5-minutes]]   | -           |   |  
| [[sma|https://github.com/smarthomeNG/plugins/blob/master/sma/README.md]]  | Unterstützung für SMA Inverter SunnyBoy 5000TL-21, Sunny Tripower 8000TL-10, Sunny Tripower 12000TL-10   | ? (Robert Budde)  | psilo909  |  
| [[(sma_em)|https://github.com/smarthomeNG/plugins/tree/develop/sma_em]] ```SP```| Plugin zum Auslesen der SMA Energy Meter Netzwerk Multicasts, ***ab SmartHome v1.3***  | [[psilo909|https://knx-user-forum.de/forum/supportforen/smarthome-py/1030610-sma_em-plugin]]  |   |  
| [[smarttv|https://github.com/smarthomeNG/plugins/blob/master/smarttv]] ```SP``` | Anbdindung (Remote Control) von SmartTV Geräten    | ?           |  psilo909 |  
| [[smawb|https://github.com/smarthomeNG/plugins/blob/master/smawb/README.md]]  | Anbindung einer oder mehrerer SMA-Sunny-WebBox(en) | ? (Brootux)  |   |  
| [[sml|https://github.com/smarthomeNG/plugins/blob/master/sml/README.md]]  | Auslesen von Stromzählern via SML-Protokoll | ohinckel   |   |  
| [[snom|https://github.com/smarthomeNG/plugins/blob/master/snom/README.md]]  | Telefonbuch Anbindung für Snom Telefone  | ? (mknx)  |   |  
| [[solarlog|https://github.com/smarthomeNG/plugins/blob/master/solarlog/README.md]]  | Auslesen der Web-Seite eines SolarLog  | ?           |   |  
| [[sonos|https://github.com/smarthomeNG/plugins/blob/master/sonos/README.md]]  ```SP```| Anbindung von Sonos Geräten ([[Hinweise auf neue Versionen|https://knx-user-forum.de/forum/supportforen/smarthome-py/35587-immer-aktuell-sonos-broker-und-sonos-plugin-howto]])  | [[pfischi|https://knx-user-forum.de/forum/supportforen/smarthome-py/25151-sonos-anbindung]]   |   |  
| [[speech|https://github.com/smarthomeNG/plugins/blob/master/speech/README.md]]  | Sprach Parser  | ?      |   |  
| [[sqlite|https://github.com/smarthomeNG/plugins/blob/master/sqlite/README.md]] ```SP``` | Integration einer SQLite Datenbank - kompatibel mit smartVISU 2.7   | ?           |   |  
| [[sqlite_visu2_8|https://github.com/smarthomeNG/plugins/blob/master/sqlite_visu2_8/README.md]] ```SP``` | Integration einer SQLite Datenbank - zu verwenden für smartVISU 2.8  | ?           |   |  
| [[squeezebox|https://github.com/smarthomeNG/plugins/blob/master/squeezebox/README.md]]  | Anbindung von Squeezebox Devices. Eine laufender Logitech Media Server wird benötigt.   | [[Robert|https://knx-user-forum.de/forum/supportforen/smarthome-py/28692-√-neues-plugin-logitech-squeezebox-anregungen]]  | onkelandy, Sandman60, cmalo, brandst |  
| [[systemair|https://github.com/smarthomeNG/plugins/blob/master/systemair/README.md]] ```SP``` | Unterstützung für Systemair residential air units über Modbus, ***seit SmartHomeNG v1.2***    | [[pfischi|https://knx-user-forum.de/forum/supportforen/smarthome-py/939623-systemair-modbus-plugin-zentrale-l%C3%BCftungsanlage]]  |  |  
| [[tankerkoenig|https://github.com/smarthomeNG/plugins/blob/master/tankerkoenig/README.md]] ```SP``` | [[Benzinpreise|tankerkoenig]], ***seit SmartHomeNG v1.2***   | [[psilo909|https://knx-user-forum.de/forum/supportforen/smarthome-py/938924-benzinpreis-plugin]]  | Sandman60  |  
| [[tellstick|https://github.com/smarthomeNG/plugins/blob/master/tellstick/readme.md]]  | Unterstützung für TellStick und TellStick Duo RF Transmitter  | ? (Matthieu Gaigniere)  |   |  
| [[(traffic)|https://github.com/smarthomeNG/plugins/tree/develop/traffic]] ```SP``` | Abfrage der Reisezeit über die Google Directions API | psilo909  |   |  
| [[uzsu|https://github.com/smarthomeNG/plugins/blob/master/uzsu/README.md]] | Universelle Zeitschaltuhr   | cmalo (Niko Will)  | Sandman60, cmalo  |  
| [[visu_smartvisu|https://github.com/smarthomeNG/plugins/blob/master/visu_smartvisu/README.md]] ```SP``` | [[smartVISU Unterstützung: Autogenerierung von Seiten, Widget Handling|Visu_Unterstützung_in_v1.2]], ***seit SmartHomeNG v1.2***  | msinn   | psilo909  |  
| [[visu_websocket|https://github.com/smarthomeNG/plugins/blob/master/visu_websocket/README.md]] ```SP``` | [[Websocket Protokoll für Visus (smartVISU, etc.)|Visu_Unterstützung_in_v1.2]], ***seit SmartHomeNG v1.2***  | msinn    |  psilo909 |
| [[volkszähler|https://github.com/smarthomeNG/plugins/blob/master/volkszaehler/README.md]]  | Auslesen von Energiemessern und Sensoren, die das S0 Protokoll unterstützen  | ? (st0ne)   | brandst |  
| [[vr100|https://github.com/smarthomeNG/plugins/blob/master/vr100/README.md]]  | Anbindung eines Vorwerk Kobold VR100 Staubsaugers. Der Kobold muss mit einem Bluetooth Modul ausgerüstet sein | ? (Robert Budde)  |   |  
| [[wettercom|https://github.com/smarthomeNG/plugins/blob/master/wettercom/README.md]]  | Integration von Wetter.COM   | ? (Jan N. Klug) | psilo909  |  
| [[whatsapp|https://github.com/smarthomeNG/plugins/blob/master/whatsapp/README.md]]  | Anbindung von Whatsapp über Yowsup 2 | ? (mode2k) |   |  
| [[wol|https://github.com/smarthomeNG/plugins/blob/master/wol/README.md]] ```SP``` | Wake on LAN     | cmalo           |   |  
| [[(wunderground) |https://github.com/smarthomeNG/plugins/blob/develop/wunderground/README.md]] ```SP``` ```MI```  | Abfrage der Daten des Wetterdienstes Wunderground.com, ***ab SmartHomeNG v1.3***              | msinn   |   |  
| [[xbmc|https://github.com/smarthomeNG/plugins/blob/master/xbmc/README.md]]  | Anbindung von XBMC v12 (Frodo) oder neuer  | ggf. cmalo (mknx) |  onkelandy |
| [[(Xiaomi) |https://github.com/smarthomeNG/plugins/blob/develop/xiaomi/README.md]] ```SP``` ```MI```  | Auslesen von Xiaomi Mi Flora Pflanzensensoren, ***ab SmartHomeNG v1.3***    | [[psilo909|https://knx-user-forum.de/forum/supportforen/smarthome-py/1027133-plugin-xiaomi-mi-plant-flowers-tester-light-monitor]]  |  Sandman60 |  
| [[xmpp|https://github.com/smarthomeNG/plugins/blob/master/xmpp/README.md]]  | Unterstützung des  Extensible Messaging and Presence Protocol (XMPP). Unterstützt z.Zt. nur das Senden von Nachrichten  | ? (Skender Haxhimolla)  |   |  
| [[(yamaha) |https://github.com/smarthomeNG/plugins/blob/develop/yamaha/README.md]] ```SP```  | Plugin um Yamaha RX-V und RX-S Receiver zu kontrollieren, ***ab SmartHomeNG v1.3***    | rthill   |  Sandman60 |  

Hinweise zu der Liste:

<sup>1</sup> Links am Plugin Namen verweisen auf die README.md Datei des Plugins

<sup>2</sup> Ein ```SP``` hinter dem Plugin Namen zeigt an, dass es bereits ein SmartPlugin ist, ein ```MI``` hinter dem Plugin Namen zeigt an, dass es Multi-Instance fähig ist.

<sup>3</sup> Wenn ein Plugin Name in Klammern steht, ist dieses Plugin (noch) nicht im aktuellen Release (MASTER-Branch) enthalten

<sup>4</sup> Links an der Plugin Beschreibung verweisen auf (vorwiegend deutschprachige) Anwenderdokumentation im Wiki

<sup>5</sup> Links am Namen des Maintainers verweisen auf den Support Thread für das Plugin

<sup>6</sup> Wenn unbekannt ist, ob das jeweilige Plugin aktuell maintained wird ist in der Spalte ein '?' angegeben, evtl. gefolgt von der Angabe des ursprünglichen Autors. Es ist nicht bei allen Plugins bekannt, ob sie aktuell funktionsfähig sind. Das gilt für Plugins mit unbekanntem Maintainer.


## Plugins außerhalb des SmartHomeNG Repository ##

Die folgenden Plugins sind in den Repositories der jeweiligen Autoren zu finden.

| Plugin Name    | Beschreibung / Funktion      | Autor  |  
|  ------------- |-----------------------------	| :-------------------------: |  
| [[Autoblind |https://github.com/i-am-offline/smarthome.plugin.autoblind/blob/master/README.md]]  | Zustandsautomat z. B für automatische Steuerung der Beschattung etc.   | [[i-am-offline|https://knx-user-forum.de/forum/supportforen/smarthome-py/824759-automatische-beschattung]]  |  
| [[denon|https://github.com/mworion/denon/blob/master/README.md]]  | Denon AVR Unterstützung (noch in BETA)  | mworion  |  
| [[nibeuplink|https://github.com/SgtSeppel/nibeuplink/blob/master/README.md]]  | Anbindung von Nibe Uplink Wärmepumpen   | SgtSeppel  |  
| [[twitter |https://github.com/pfischi/shTwitter/blob/master/README.md]]  | Twitter Anbindung   | pfischi  |  
| [[vdr |https://github.com/mworion/vdr/blob/master/README.md]]  | Ansteuerung der VDR Software auf Linux Systemen    | mworion  |  

