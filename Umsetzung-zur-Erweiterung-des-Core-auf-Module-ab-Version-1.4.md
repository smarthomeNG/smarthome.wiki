Bis zur Version 1.3 sind Features im Allgemeinen rein als Plugins implementiert worden um den Kern der Software klein und kompakt zu halten.

Das führte jedoch zu Problemen, wenn diese Features aus anderen Plugins genutzt werden sollen.

* Es musste sichergestellt werden, das Plugins mit dem Feature vor den nutzenden Plugins geladen/initialisiert werden
* Wenn nutzende Plugins dazu die Konfiguration des implementierenden Plugins ändern mußten (Blockly/Backend) war es endgültig unübersichtlich und fehlerträchtig

## Module 

Als Zwischenschicht zwischen dem Kern der Software und den Plugins sind Module eingeführt worden. Diese Module können je nach Konfiguration der Installation geladen werden (oder auch nicht).

Alle konfigurierten Module werden geladen und initialisiert, __bevor__ die Plugins geladen werden. Damit stehen die implementierten Klassen oder Funktionen den Plugins zur Verfügung.

Die Module werden in einem Verzeichnis **modules** abgelegt und mit einem Loader ähnlich zum Plugin-Loader geladen.

Die Konfiguration der Module erfolgt durch eine Datei **etc/module.yaml**, die einen zu **etc/plugin.yaml** kompatiblen Syntax hat:

```yaml
modul1:
    class_name: testmodul
    class_path: modules.testmodul
    param1: x
    param2: y
    param3: z
```

> Module können Parameter haben, müssen aber nicht.

Folgende Module existieren bereits:

### backend html

Grundkonfiguration von CherryPy. Damit wird es möglich, mehreren voneinander unabhängigen Plugins eine Browserschnittstelle für SmartHomeNG zur Verfügung zu stellen. 
So kann ein Blockly Logik Editor als unabhängiges Plugin implentiert werden und muss nicht mit dem Backend Plugin verwoben sein.

Auf diesem Modul aufbauend gibt es bereits eine Implementation für Blockly (Logiken grafisch erstellen), WebServices (Items abfragen über eine URL) und das Backend (Administration von SmartHomeNG über einen Webbrowser).


### Weitere Modulideen

#### Database

Die Diskussion das Datenbank Layer in den Core zu ziehen ist nicht neu. Damit könnten Plugins Datenbanken für beliebige Zwecke nutzen.

Das bisherige database Plugin zum Aufzeichnen von Timelines würde erhalten bleiben, es würde allerdings das database Modul nutzen, um die Datenbank Kernfunktionen auszuführen.

#### mqtt Protokoll (und evtl. auch andere Protokolle)

Wenn das mqtt Protokoll im Core implementiert ist, würde das bisherige mqtt Plugin nur noch ein Interface sein, um direkt auf mqtt Messages zuzugreifen.

Andere Plugins, die ein logisches Protokoll zur Steuerung von Devices auf dem mqtt Protokoll aufsetzen, könnten sehr einfach die mqtt Implementierung nutzen und müssten nur ihr eigenes logisches Protokoll implementieren.
