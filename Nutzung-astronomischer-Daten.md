## Übersicht

Grundlegende astronomische Daten werden bereits von den Systemitems bereitgestellt. Für die Nutzung in der Visualisierung und die Nutzung in KNX müssen die Daten ggf. unterschiedlich formatiert werden. In der Visualisierung genügt es, auf das Systemitem direkt zuzugreifen. KNX benötigt je nach DPT ein entsprechend vorformatiertes Item.

### Visualisierung (mit SmartVisu)

`Sonnenaufgang {{ basic.formula('Sonnenaufgang', 'env.location.sunrise', 'time') }}`

Erläuterung:

_env.location.sunrise_ ist dabei das Systemitem, dass von SmarthomeNG fertig bereitgestellt wird. Mit _time_ wird dann nur noch die Ausgabe formatiert - in diesem Fall wird also die bereitgestellte Angabe _2016-08-11 06:02:56.375006+02:00_ umformatiert in _06:02_.