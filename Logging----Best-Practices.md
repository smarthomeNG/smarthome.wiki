Die im folgenden beschriebene Logging Konfiguration erzeugt zwei Logfiles:

* Ein Hauptlog (smarthome.log), welches alle WARNINGs, ERRORs und CRITICAL errors des Cores und aller Plugins empfängt
* Ein Zusatzlog (smarthome-additional.log), welches frei konfigurierbar Logeinträge verschiedener Module und Plugins empfängt.

Das hat den Vorteil, dass das Hauptlog übersichtlich bleibt weil dort nur Warnungen und Fehler eingetragen werden. Anderseits kann man für einen oder mehrere Teile von SmartHomeNG der einen besonders interessiert, den Loglevel auf INFO oder DEBUG hochsetzen, ohne den Loglevel des Root-Loggers anzuheben und sich im Hauptlog durch Mengen von Einträgen wühlen zu müssen, die einen nicht interessieren.

Die grundsätzliche Konfiguration des Loggings sieht dann so aus:

```yaml
version: 1
disable_existing_loggers: False
formatters:
  simple:
    format: '%(asctime)s %(levelname)-8s %(threadName)-12s %(message)s'
    datefmt: '%Y-%m-%d  %H:%M:%S'
  detail:
    format: '%(asctime)s %(levelname)-8s %(module)-12s %(threadName)-12s %(message)s -- %(filename)s:%(funcName)s:%(lineno)d'
    datefmt: '%Y-%m-%d %H:%M:%S'

handlers:
  console:
    class: logging.StreamHandler
    formatter: simple
    stream: ext://sys.stdout
  file:
    class: logging.handlers.TimedRotatingFileHandler
    formatter: simple
    level: WARNING
    when: midnight
    backupCount: 7
    filename: ./var/log/smarthome.log
    encoding: utf8
  file_additional:
    class: logging.handlers.TimedRotatingFileHandler
    formatter: simple
    level: DEBUG
    when: midnight
    backupCount: 7
    filename: ./var/log/smarthome-additional.log
    encoding: utf8

loggers:
  __main__:
    level: WARNING
    handlers: [file]

root:
    level: WARNING
    handlers: [file]
```

Sie loggt nur Warnungen und Fehler in das Hauptlog. Das Zusatzlog wird nicht beschrieben.
