# Vorschlag zur Erweiterung des Cores

## Ausgangslage

Bisher wurde bei Features die in den Core implementiert werden sollten diskutiert, dass der Core schlank bleiben sollte. Features sind deshalb im allgemeinen rein als Plugins implementiert worden.

Das führt jedoch zu Problemen, wenn diese Features aus anderen Plugins genutzt werden sollen.

* Es muss sichergestelt sein, dass das Plugin mit dem Feature vor den nutzenden Plugins geladen/initialisiert wird
* Wenn nutzende Plugins dazu die Konfiguration des implementierenden Plugins ändern müssen (Blockly/Backend) wird es endgültig unübersichtlich bzw. kaum handlebar

Es ist deshalb sinnvoll weitere Features in den Core zu implementieren. Allerdings sollte die "schlankheit" des Cores dabei erhalten bleiben.

## Vorschlag

Weitere Features sollten in Form von Modulen implementiert werden, die aus eigenen Dateien bestehen (analog zu Plugins). Diese Module können je nach Konfiguration der Installation geladen werden (oder auch nicht).

Alle konfigurierten Module werden geladen und initialisiert, bevor die Plugins geladen werden. Damit stehen die implementierten Klassen oder Funktionen den Plugins zur Verfügung.

Die Module werden in einem Verzeichnis **modules** abgelegt und mit einem Loader ähnlich zum Plugin-Loader geladen.

Die Konfiguration der Module erfolgt durch eine Datei **etc/module.yaml**, die einen zu **etc/plugin,yaml** kompatiblen Syntax hat:

```yaml
modul1:
    class_name: testmodul
    class_path: modules.testmodul
    param1: x
    param2: y
    param3: z
```

## Ideen für Module

Folgende Module schweben mir initial vor:

### backendhtml

Grundkonfiguration von CherryPi. Damit wird es möglich, mehrere voneinander unabhängige Plugins eine html Oberfläche für SmartHomeNG zur Verfügung zu stellen. So kann ein Blockly Logik Editor als unabhängiges Plugin implentiert werden und muss nicht mit dem Backend Plugin verwoben sein.

### database

Die Diskussion das Datenbank Layer in den Core zu ziehen ist nicht neu. Damit könnten Plugins Datenbanken für beliebige Zwecke nutzen.

Das bisherige database Plugin zum Aufzeichnen von Timelines würde erhalten bleiben, es würde allerdings das database Modul nutzen, um die Datenbank Krenfunktionen auszuführen.

### mqtt Protokoll (und evtl. auch andere Protokolle)

Wenn das mqtt Protokoll im Core implementiert ist, würde das bisherige mqtt Plugin nur noch ein Interface sein, um direkt auf mqtt Messages zuzugreifen.

Andere Plugins, die ein logisches Protokoll zur Steuerung von Devices auf dem mqtt Protokoll aufsetzen, könnten sehr einfach die mqtt Implementierung nutzen und müssten nur ihr eigenes logisches Protokoll implementieren.
