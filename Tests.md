# Tests

Um sicherzustellen, dass Funktionen innerhalb von SmartHomeNG während der Weiterentwicklung und evtl. Umstrukturierungen weiterhin funnktionieren, werden sogenannte Unittests geschrieben. Diese sind, ebenfalls wie dalles andere in SmartHomeNG, programmiert und in Python geschrieben.

Bei der Weiterentwicklung von SmartHomeNG sollten die Tests nach jeder Änderung ausgeführt. Damit kann sichergestellt werden, dass bestehende Funktionalität weiterhin fehlerfrei funktioniert und eventuelle Fehler schneller erkannt werden.


## Ausfürhung

Die Ausführung der Tests basiert auf zwei Teilen:
* `pytest` - Framework für die Testausführung
* `tox` - Utility für unterschiedliche Testsläufe

### pytests

Die Tests werden mittels `pytest` (siehe [Doku](https://docs.pytest.org/en/latest/)) ausgeführt. Dies ist ein Framework mit dem Tests strukturiert abgelegt und in unterschiedliche Dateien verteilt werden koennen. Das Framework bietet weiterehin Funktionen an mit denen diverse Testszenarien geprüft werden können.

### tox

Das Utility `tox` wird verwendet um `pytest` auszuführen. Es unterstütz allerdings auch noch weitere Features: so kann z.B. ein sogenannter Build erzeigt werden in dem unterschiedliche "Environments" konfiguriert werden die unterschiedliche Aufgaben erledigen können. Ausserdem kann eingestellt werden, wie die Test-Discovery durchgeführt werden soll und für welche Python Versionen Tests ausgeführt werden sollen.

Damit ist es möglich die Ausfürhung so zu gestalten, dass einerseits eine Umgebung für die direkte Ausfürhung der Tests vorhanden ist, andererseits auch eine Umgebung für einen Syntax-Check (flake) oder sogar eine Umgebung um einen Dokumentationsbuild zu starten.

Bei SmartHomeNG wird allerdings nur die Ausführung der Tests sowie (bei bedar, und daher auskommentiert in der Konfiguration) des Syntax-Checks (flake).

### Ausführung in der Konsole

Möchte man die Tests nach einer weiterentwicklung ausführen, so muss der Befehl `tox` ausgeführt werden. Damit wird das Utility `tox` gestartet, welches standardmaessig `pytests` ausführt.

Ein Testlauf sieht so aus:
```
$ tox
[...]
============================= test session starts ==============================
platform linux -- Python 3.3.6, pytest-2.9.2, py-1.5.2, pluggy-0.3.1 -- /home/travis/build/smarthomeNG/smarthome/.tox/py33/bin/python3.3
cachedir: .cache
rootdir: /home/travis/build/smarthomeNG/smarthome, inifile: tox.ini
plugins: cov-2.5.1, timeout-1.2.1, betamax-0.5.1
timeout: 30.0s method: signal
collected 219 items 
tests/test_config.py::TestConfigConf::test_confread_ignores_empty_name PASSED
tests/test_config.py::TestConfigConf::test_confread_lists_spaces PASSED
tests/test_config.py::TestConfigConf::test_confread_multiline PASSED
[...]
plugins/database/tests/test_single.py::TestDatabaseSingle::test_single_returns_last_value_outside_range PASSED
plugins/database/tests/test_single.py::TestDatabaseSingle::test_single_sum PASSED
==================== 218 passed, 1 skipped in 21.50 seconds ====================
___________________________________ summary ____________________________________
  py33: commands succeeded
  congratulations :)
```

## Tests für Core

Die Tests für den SmartHomeNG Core liegen direkt im Hauptverzeichnis im Verzeichnis `tests`. Das Verzeichnis hat folgende Struktur:
  * `mock` - Verzeichnis in dem Teile des Core als Mocks (keine reale Implementierung von Klassen, sondern nur leere Hülsen)
  * `resources` - Verzeichnis in denen Dateien abgelegt werden die für die Ausfürhung von Tests notwendig sind (z.B. eigene `items.yaml`).
  * `test_XXXX.py` - Dateien in denen Tests für XXX implementiert sind (z.B. `test_config.py`)

Wenn Teile des Cores getestet werden sollen, empfiehlt es sich diese in einer entsprechenden Datei abzulegen. So sind Tests fuer das einlesen der Konfiguraton (Implementierung in `lib/config.py`) in einer Datei mit dem Namen `test_config.py` abgelegt. Oder Tests für Funktionen aus `lib/utils.py` liegen demnach in `test_util.py`.

Bei der Ausfürhung der Tests werden dort alle Tests berücksichtig, die im `tests/` Verzeichnis liegen und dem Namensschema `test_XXX.py` entsprechen.

## Tests für Plugins

Sobald in dem jeweiligen Pluginverzeichnis sich ein Verzeichnis `tests/` befindet werden aus diesem alle Dateien mit dem Schema `test_*.py` in die Test-Suite eingebunden. Es wird das gleiche Verfahren angewendet, welches auch für die Core-Tests verwendet wird, die sich im Hauptverzeichnis im `tests/` Verzeichnis befinden.

