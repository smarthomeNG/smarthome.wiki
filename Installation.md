# Installation

Um SmartHomeNG nutzen zu können, braucht es nicht viel. Für jemanden, der erstmalig SmartHomeNG installiert bietet es sich an zum Kennenlernen eine virtuelle Maschine zu erstellen und dort als Betriebssystem ein aktuelles Debian (>= 8.3) oder Ubuntu (>= 15.x) zu verwenden. Da SmartHomeNG in den meisten Fällen im Hintergrund laufen wird, benötigt das System keine grafische Benutzeroberfläche und kann entsprechend schlank installiert werden.

Eine brauchbare Grundlage wäre eine VM mit 512MB RAM und zwischen 20GB und 60GB Plattenplatz.

Wenn man schon weiter ist und sich dazu entschieden hat das System dauerhaft zu installieren und für das eigene Eigenheim zu nutzen kann man auf verschiedene Hardware setzen:
## Raspberry Pi
Vorteile: 
* recht günstig im Einstieg, auch gebraucht zu bekommen
* weit verbreitet
Nachteile: 
* Standardmäßig wird nur eine SD-Karte als Massenspeicher unterstützt
* Empfindlich, braucht eine sehr stabile Spannungsversorgung
* ARM Plattform, es gibt nicht für alles fertige Pakete zum Download

## NAS wie z.B. Synology
Vorteile:
* zumeist bereits vorhanden
* Leistung reicht für SmartHomeNG meist aus.
Nachteile:
* Es sind nicht immer alle Pakete verfügbar, abhängig von der Plattform und vom Prozessortyp
* Bei Systemsoftware Updates des NAS werden zusätzliche Einstellungen oft wieder überschrieben

## Intel NUC (z.B. DN2820FYKH0) oder vergleichbar
Vorteile:
* verschiedene Hardwareausstattungen möglich
* niedriger Verbrauch
* SSD kann verwendet werden (60GB oder 120GB macht Sinn)
Nachteile:
* teurer (z.B. bei 4GB RAM, 60GB SSD um 200 EUR)

Wenn nun die Hardware beschafft ist bzw. die Entscheidung für eine VM getroffen wurde, kann es losgehen mit der Installation.

#Aktuell für Debian 8.3
[[Komplettanleitung Installation knxd, SmartHomeNG, smartVISU, 1-Wire (Debian 8.3)|https://github.com/smarthomeNG/smarthome/wiki/Komplettanleitung]]

[[Installation von knxd|Installation_knxd]]

[[Manueller Build von knxd, genutzt für Synology RS815+ (Avoton CPU)|Manueller-Build-von-libpthsem-KNXD]]

[[InfluxDB Datenbank|Installation_InfluxDB]]

[[Grafana Server|Installation_Grafana]]

#Veraltete Anleitungen

hier sind nicht mehr alle Daten aktuell und müssen ggf. auf neue Pfade und Gegebenheiten angepaßt werden

[[Komplettanleitung Installation smarthome.py, smartVISU, eibd und 1-Wire (Debian 7.x oder Ubuntu 14.x)|Komplettanleitung-Installation-smarthome.py,-smartVISU,-eibd-und-Onewire-auf-Debian--7.x-oder-Ubuntu---14.04]]

[[Installation-InfluxDB,-Grafana-und-Plugin|Installation-InfluxDB,-Grafana-und-Plugin]]

[[Raspberry Pi (deutsch)|Installation-SmartHome.pi]]

[[Raspberry Pi (englisch)|Installation-SmartHome.pi-(english)]]
[[Raspberry B+ Model|SmartHome.pi-auf-B-Plus-model]]

[[Raspberry 3 mit Image von 2013|Raspberry3_OldImage]]
[[Standard Debian System|Standard-Debian]]
