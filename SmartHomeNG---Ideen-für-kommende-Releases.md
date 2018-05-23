# Ideen für neue Features für das Release 1.5

Es handelt sich hier um Ideen. Es ist nicht garantiert, dass alle diese Features ihren Weg in die SmartHomeNG Version 1.5 finden. Einige Features schaffen es vielleicht erst in spätere Releases oder stellen sich als nicht umsetzbar heraus.

## Core

* Core rework: Move methods from bin/smarthome to lib.item, lib.plugin, ... 
* Prüfung der Python Requirements vor dem Systemstart
* Reload-Möglichkeit für Plugins zur Laufzeit
* Neue Netzwerk Library
* Reload Möglichkeit der Logging Konfiguration zur Laufzeit
* Schreibender Zugriff auf Konfigurationsdateien (yaml) - Bisher ist ein schreibender Zugriff nur für /etc/logic.yaml über das neue Logics-API implementiert.
* Mac OS Kompatibilität für SmartHomeNG
* Items zur Laufzeit erstellbar, umbenennbar und löschbar machen (vermutlich erst nach v1.5)

Das ist was für v2.0: 
* Konfigurationen im `conf`-Format werden nicht mehr unterstützt, `yaml`-Format wird zwingend


## Module

* http: Zentale Basic Auth Konfiguration für alle Webinterfaces von Plugins
* mqtt: Neues Modul, um die Kernfunktionalität von MQTT für mehrere Plugins zugänglich zu machen
* database: Neues Modul, um Funktionen für den Zugriff auf Datenbanken bereitzustellen (`lib/db.py` wird zum Modul, das `database`-Plugin wird es dann nutzen)


## Plugins

### Backend Plugin

* Items:
  * Items zur Laufzeit erstellen, umbenennen und löschen (vermutlich erst nach v1.5)
* Logiken:
  * Anzeige- u. Editiermöglichkeit für User-Parameter
* Szenen:
  * Reload Möglichkeit für Szenen
  * Editor für Szenen Konfiguration
  * Anlegen und Löschen von Szenen
* Plugins:
  * Konfiguration von Plugins
* Logging:
  * Konfiguration des Loggings
