# Konfiguration

Die Codebasis von SmartHomeNG ist in der Programmiersprache Python geschrieben. Python ist 

* kostenlos
* einfach zu erlernen
* elegant in der Anwendung
* objektorientiert
* Open-Source-Software
* plattformunabhängig 
(allerdings werden derzeit bei SmartHomeNG Linux-Besonderheiten genutzt so das z.B. Windows derzeit nicht genutzt werden kann)
* multi-threaded

Wichtig für den Einsteiger ist es zu wissen, dass Python peinlich genau auf Einrückungen achtet. Etwas wie
```
def foo(a):
   bar = a
 d = a
   x = a
```
führt unweigerlich zu Fehlern. Auch ist ein Mischen von TAB und Leerzeichen oftmals eine Fehlerquelle. Um diese Quellen von Ärgernissen auszuschalten, macht es Sinn einen Editor zu verwenden, den man von vorne herein auf **UTF-8 ohne BOM** und umwandeln von **TAB in 4 Leerzeichen** einstellen kann. 

Passende Editoren sind z.B.

| Plattform     | Editor |
| ---     | :--- |
| Linux | emacs (nano oder vi ginge zur Not auch)
| Windows | [Notepad++](www.notepad-plus-plus.org) 
| Mac | TextWrangler |

Ein guter Editor unterstützt dann auch mit der richtigen Syntaxeinfärbung.

```
def foo(a):
   bar = a
   d = a
   x = a
```

Gute Einführungen zu Python sind [[hier|Python]] zu finden. 

# Verzeichnisse in SmartHomeNG
Die Verzeichnisse sind im Hauptverzeichnis von smarthome zu finden, für gewöhnlich im Ordner **"/usr/local/smarthome/"**.

| Verzeichnis| Beschreibung / Inhalt |
| ---     | :--- |
|bin 	  | Hauptmodul von SmarthomeNG |
|dev 	  | Grundgerüst und Infos zur Pluginentwicklung |
|doc 	  | Wird einmal die Dokumentation enthalten |
|etc 	  | enthält mindestens **smarthome.conf**, **plugin.conf** und **logic.conf**. In diesen Dateien befindet sich die Konfiguration des Grundsystems |
|examples | Beispiele für Items|
|items 	  | Items |
|lib 	  | Modulbibliothek für das Hauptprogramm
|logics   | Jede Logik bekommt hier eine kleine Datei mit Python Code
|plugins  | Modulbibliothek für die Plugins. Jedes Plugin hat sein eigenes Unterverzeichnis
|scenes   | Gespeicherte Szenen
|tests    | Hilfsprogramme zum Testen von Modulen des Systems
|tools    | Hilfsprogramme 
|var 	  | Daten die vom SmartHomeNG zur Laufzeit gespeichert und gelesen werden  also z.B. Logdateien, cache, sqlite Datenbank, etc.

## Dateien in etc

Während der Installation sind im Unterverzeichnis **etc** bereits drei Dateien erstellt worden: **smarthome.conf**, **plugin.conf** und **logic.conf**. 

### smarthome.conf
In der **smarthome.conf** wird notiert, wo sich die Installation befindet und welche Zeitzone als Basis genommen werden soll:
```
# smarthome.conf
lat = 50.123
lon = 14.67
elev = 36
tz = 'Europe/Berlin'
```
### plugin.conf

Die **plugin.conf** enthält die Konfigurationsanweisungen für alle Plugins, die benutzt werden sollen.

```
# plugin.conf
[knx]
   class_name = KNX
   class_path = plugins.knx
   host = 127.0.0.1
   port = 6720
#   send_time = 600 # update date/time every 600 seconds, default none
#   time_ga = 1/1/1 # default none
#   date_ga = 1/1/2 # default none
[visu]
    class_name = WebSocket
    class_path = plugins.visu
    smartvisu_dir = /var/www/html/smartVISU
[cli]
    class_name = CLI
    class_path = plugins.cli
    ip = 0.0.0.0
    update = True
[sql]
    class_name = SQL
    class_path = plugins.sqlite
```

Ab Version 1.2 gibt es ein neues Plugin für das Backend. Dabei kann man dann über einen Browser das gleiche erreichen wie über das CLI-Plugin, nur etwas komfortabler. Das Backend bindet man dann ein über:

```
[BackendServer]
    class_name = BackendServer
    class_path = plugins.backend
    updates_allowed = True
    user = admin
    password = xxxx
    language = de    
    threads = 8
    #ip = 0.0.0.0
    #port = 8383
```

Für die weitere Einrichtung und Konfiguration von Plugins geht es [[hier|Plugins]] weiter.

### logic.conf

In der **logic.conf** werden die Logiken eingetragen. Der Name jeder Logik kommt zwischen zwei eckige Klammern, der Eintrag **filename** verweist auf die Python-Datei die dann aufgerufen wird, wenn die Logik abgearbeitet werden soll. **crontab** schreibt fest, dass die Logik zu bestimmten Zeiten ausgeführt werden soll. watch_item bestimmt, welche Items die Logik aufrufen können:

```
# logic.conf
[InitSmarthomeNG]
    filename = InitSmartHomeNG.py
    crontab = init
    
[Beispiellogik]
    # Umgebungsvariablen des Systems werden aktualisiert, z.B. Diskusage
    filename = Beispiel.py
    watch_item = *:Logikaufruf | item1.* | parent.item2
    crontab = init | 0,5,10,15,20,25,30,35,40,45,50,55 * * * # run every 5 minutes
```

Für die weitere Konfiguration von Logiken geht es [[hier|Logiken]] weiter.

### Weitere Dateien

Zusätzlich sind ab der Version 1.2 auch noch **logging.yaml**, **plugin.conf.default** und **smarthome.conf.default** zu finden.
Während sich der Inhalt der **.default** Dateien als Beispieldatei selbst erklärt, ist die **logging.yaml** noch erklärungsbedürftig: 
Im gesamten Programmcode sind Anweisungen verteilt, die bestimmte Programmzustände loggen, also mitnotieren. Im einfachsten Fall sind das einfache Meldungen die z.B. den Start eines Plugins melden oder aber das setzen eines Items durch die Visu oder aber das Ausführen einer Datenbankkomprimierung. Es sind aber auch Meldungen dabei, die über Fehler berichten, z.B. wenn ein Item das über die Visu akualisiert werden soll, gar nicht existiert oder wenn zum Beispiel ein Plugin einen Fehler bei der Abfrage von Daten eines Stromzählers meldet.

Mit der **logging.yaml** kann man ziemlich fein steuern von welchen Modulen man welche Meldungen bekommen möchte. Sucht man beispielsweise einen hartnäckigen Fehler in einem neuen Plugin **Foo**, dann kann man das Logging für alle anderen Plugins gezielt reduzieren so das man sich aufs Wesentliche konzentrieren kann.

Um die Logging-Funktion nutzen zu können, ist es zuerst nötig, das Pythonmodul yaml zu installieren. Dies funktioniert je nach Python-Version und Image durch einen der beiden Befehle:
```
sudo pip install pyyaml
sudo pip-3.2 install pyyaml
```

Die einzelnen Konfigurationseinträge haben die folgende Bedeutung:

**formatters**: Definiert das Ausgabeformat der einzelnen Loggingeinträge. Mehrere unterschiedliche formatter können dazu verwendet werden, um unterschiedlich aussehende Logdateien zu erzeugen.

**handlers**: Handler definieren die Log-Behandlungsroutinen/Ausgabekanäle die verwendet werden. In Python gibt es bereits mehrere vorimplementierte und mächtige Handler, die in der [Python Doku](https://docs.python.org/3.4/library/logging.handlers.html#module-logging.handlers) beschrieben sind.

**loggers**: Hier werden die einzelnen Logger definiert und was mit diesen Einträgen passiert, welche handler und formatter verwendet werden. Das Level konfiguriert dabei die Logtiefe für die einzelne Komponente. Bei den loggern ist nun möglich, einzelne Plugins oder Libs im Debug protokollieren zu lassen. Dazu sind in der Konfiguration bereits einige Beispiele.

**Root**: Hier ist die Konfiguration des Root-Loggers der für die ganze Anwendung gilt. Dieser Root-Logger wird für alle Komponente verwendet die nicht unter "loggers:" konfiguriert sind.

Weitere Infos zur Konfiguration sind in der Python Doku zu finden: [Logging Facility for Python](https://docs.python.org/3.4/library/logging.html#module-logging), [Logging Configuration](https://docs.python.org/3.4/library/logging.config.html#module-logging.config)

In Plugins sollte der Logger in der __init__ Methode folgendermaßen angegeben werden, damit die Logging-Konfiguration auch einwandfrei funktioniert. __name__ wird dabei automatisch zum Namen des Plugins.
```
self.logger = logging.getLogger(__name__)
```
Wenn in einem Plugin der Logger nicht mit voriger Zeile initialisiert wird, muss das Plugins im "loggers"-Segment anders (ohne plugins.) angegeben werden:
```
  loggers:
   DWD:
     level: DEBUG
```

Die **logging.yaml** Datei sieht standardmäßig so aus und befindet sich im etc-Verzeichnis.
```
version: 1
disable_existing_loggers: False
formatters:
  simple:
    format: '%(asctime)s %(levelname)-8s %(threadName)-12s %(message)s'
    datefmt: '%Y-%m-%d  %H:%M:%S'
  detail:
    format: '%(asctime)s %(levelname)-8s M:%(module)-14s T:%(threadName)-16s %(message)s -- %(filename)s:%(funcName)s:%(lineno)d'
    datefmt: '%Y-%m-%d %H:%M:%S'

handlers:
  console:
    class: logging.StreamHandler
    formatter: detail
    stream: ext://sys.stdout
  file:
    class: logging.handlers.TimedRotatingFileHandler
    level: DEBUG
    formatter: detail
    when: midnight
    backupCount: 7
    filename: ./var/log/smarthome.log
loggers:
  plugins.knx:
    handlers: [file, console]
    level: INFO
#  lib.scheduler:
#    handlers: [file, console]
#    level: DEBUG
#  plugins.cli:
#    handlers: [console]
#    level: DEBUG
root:
    level: INFO
    handlers: [file, console]
```

## Dateien in items

Hier finden sich die Dateien mit den Items. Es ist egal, wie viele Dateien hier abgelegt wurden. Alle Dateien die die Endung .conf besitzen, werden beim Start von SmartHomeNG gelesen und in die Struktur von SmartHomeNG eingebaut.
Eine genaue Beschreibung des Aufbaus findet sich [[hier|Items-und-Eval]].

**Aus Gründen der Übersichtlichkeit macht es durchaus Sinn, die .conf-Dateien nach Räumen oder nach thematischen Gesichtspunkten aufzusplitten und die jeweiligen Items dort zu parametrieren.**

**Beispielsweise:**
* eg_kueche.conf
* eg_wohnzimmer.conf
* og_schlafzimmer_eltern.conf
* og_schlafzimmer_ryan.conf
* terrasse.conf
* kwl.conf
* zentralheizung.conf
* ...

**Wichtig: Wenn eine Item-Datei oder eine Logic-Datei neu erstellt oder geändert worden ist oder ein neues Plugin implementiert werden soll, muss SmartHomeNG neu gestartet werden.**

Der Dienst kann über den entsprechenden Befehl "systemctl" neu gestartet werden.
```
sudo systemctl restart smarthome.service
```

## Weiterführende Themen

[[UZSU (Universelle Zeitschaltuhr)|UZSU-(Universelle-Zeitschaltuhr)]]
