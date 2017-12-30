# Planungen für SmartHomeNG v1.5

### Core:
* Items:
  * Attribut **update_by** hinzugefügt
  * Initialisierung von prev_update und prev_change für Items mit gecachtem Value korrigiert

### Plugins (neue Plugins und Pluginerweiterungen): 
* Backend:
  * Anzeige für Attribut **update_by** hinzugefügt
* Enigma2:
  * Methode set_power_state hinzugefügt
* LIRC:
  * Parameter `instance` ist nun optional und kann dann angegeben werden, wenn Mulit-Instance verwendet wird
* RCSwitch-PI:
  * Fehlender Import im Code, Troubleshooting-Section in der README erweitert
* CLI:
  * In der Liste der Logiken wird nun wieder der Zeitpunkt des nächsten Laufs angezeigt
* ComfoAir:
  * Prüfung der `comfoair_trigger` Einstellung korrigiert

### Dokumentation
* bisher nichts
