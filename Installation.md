# Installation

Um SmartHomeNG nutzen zu können, braucht es nicht viel. Für jemanden, der erstmalig SmartHomeNG installiert bietet es sich an zum Kennenlernen eine virtuelle Maschine zu erstellen und dort als Betriebssystem ein aktuelles Debian (>= 8.3) oder Ubuntu (>= 15.x) zu verwenden. Da SmartHomeNG in den meisten Fällen im Hintergrund laufen wird, benötigt das System keine grafische Benutzeroberfläche und kann entsprechend schlank installiert werden.

Eine brauchbare Grundlage wäre eine VM mit 512MB RAM und zwischen 20GB und 60GB Plattenplatz.

Wenn man schon weiter ist und sich dazu entschieden hat das System dauerhaft zu installieren sowie für das  Eigenheim zu nutzen, kann man auf verschiedene Hardware setzen:
## Raspberry Pi 1, 2 oder 3, jeweils Modell B oder B+
### Vorteile: 
* recht günstig im Einstieg, auch gebraucht zu bekommen
* weit verbreitet
* fertiges Image verfügbar [siehe->](https://knx-user-forum.de/forum/supportforen/smarthome-py/979095-smarthomeng-image-file) (danke Onkelandy)

### Nachteile: 
* Standardmäßig wird nur eine SD-Karte als Massenspeicher unterstützt - Hochwertige SD-Karte wird dringend empfohlen
  aufgrund der häufigen Schreibzyklen (Problem kann jedoch durch Auslagerung der Dateien auf beispielsweise 
  separaten USB-Stick ausgelagert werden [siehe->](https://knx-user-forum.de/forum/supportforen/smarthome-py/862047-wie-sqlite-auf-schnelleres-medium-verlagern)
* Empfindlich, braucht eine sehr stabile Spannungsversorgung
* ARM Plattform, es gibt nicht für alles fertige Pakete zum Download

## NAS wie z.B. Synology
### Vorteile:
* zumeist bereits vorhanden
* Leistung reicht für SmartHomeNG meist aus
* Installation über Docker-Container leicht möglich

### Nachteile:
* Es sind nicht immer alle Pakete verfügbar, abhängig von der Plattform und vom Prozessortyp
* Bei Systemsoftware Updates des NAS werden zusätzliche Einstellungen oft wieder überschrieben

## Intel NUC (z.B. DN2820FYKH0) oder vergleichbar
### Vorteile:
* verschiedene Hardwareausstattungen möglich
* niedriger Verbrauch
* SSD kann verwendet werden (60GB oder 120GB macht Sinn)
* Installation über Docker-Container leicht möglich

### Nachteile:
* teurer (z.B. bei 4GB RAM, 60GB SSD um 200 EUR)

Wenn nun die Hardware beschafft ist bzw. die Entscheidung für eine VM getroffen wurde, kann es losgehen mit der Installation.

# Installation mit Docker (alle x86/amd64 Systeme)

[[Installation über Docker|Smarthome.py,-KNXD,-OneWire-und-SmartVisu-in-Docker-Containern]]

# Aktuell für Debian 8.3

[[Komplettanleitung Installation knxd, SmartHomeNG, smartVISU, 1-Wire (Debian 8.3)|https://github.com/smarthomeNG/smarthome/wiki/Komplettanleitung]]

[[Installation von knxd|Installation_knxd]]

[[Manueller Build von knxd, genutzt für Synology RS815+ (Avoton CPU)|Manueller-Build-von-libpthsem-KNXD]]

[[InfluxDB Datenbank|Installation_InfluxDB]]

[[Grafana Server|Installation_Grafana]]

# Support für Komponenten, die nicht Teil von SmartHomeNG sind

[[KNXD Support Thread|https://knx-user-forum.de/forum/öffentlicher-bereich/knx-eib-forum/39972-eibd-war-bcusdk-fork-knxd]]


# Veraltete Anleitungen

hier sind nicht mehr alle Daten aktuell und müssen ggf. auf neue Pfade und Gegebenheiten angepaßt werden

[[Raspberry Pi (deutsch)|Installation-SmartHome.pi]]

[[Raspberry Pi (englisch)|Installation-SmartHome.pi-(english)]]
[[Raspberry B+ Model|SmartHome.pi-auf-B-Plus-model]]

[[Raspberry 3 mit Image von 2013|Raspberry3_OldImage]]