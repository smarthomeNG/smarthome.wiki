# Planungen für SmartHomeNG v1.5

### Core:
* Added specific error, if smarthome.py has no right to create configuration files in /etc

* Items:
  * Attribut **update_by** hinzugefügt _*1_
  * Initialisierung von prev_update und prev_change für Items mit gecachtem Value korrigiert _*1_

* Scenes: 
  * Bugfix if "learned" file is missing _*1_

* conf to yaml converter:
  * Fixed bug if a block of comments got longer than 11 kBytes. Now up to 32 kBytes are allowed _*1_

_*1_ = evtl. als Fix-Release (v1.4.2) herausgeben


### Plugins (neue Plugins und Pluginerweiterungen): 
* Backend:
  * Anzeige für Attribut **update_by** hinzugefügt _*1_

* Enigma2:
  * Methode set_power_state hinzugefügt _*1_

* LIRC:
  * Parameter `instance` ist nun optional und kann dann angegeben werden, wenn Mulit-Instance verwendet wird

* RCSwitch-PI:
  * Fehlender Import im Code, Troubleshooting-Section in der README erweitert

* CLI:
  * In der Liste der Logiken wird nun wieder der Zeitpunkt des nächsten Laufs angezeigt _*1_

* ComfoAir:
  * Prüfung der `comfoair_trigger` Einstellung korrigiert

_*1_ = evtl. als Fix-Release (v1.4.2) herausgeben


### Dokumentation
* bisher nichts