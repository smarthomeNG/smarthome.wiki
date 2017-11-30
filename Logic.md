# **Diese Wiki Seite ist veraltet** 

### Diese Seite wird nicht mehr weiter gepflegt

#### Die aktuellen Informationen sind in der SmartHomeNG Anwenderdokumentation unter
#### https://www.smarthomeNG.de bzw. https://www.smarthomeNG.de/user zu finden.
#### &nbsp;


# Übersicht

Logiken werden in SmartHomeNG durch einfache Python Skripte bereitgestellt. Damit SmartHomeNG die Skripte findet, müssen sie unter **/usr/local/smarthome/logics/** abgelegt sein. Zusätzlich müssen diese Logiken in der Datei "logic.conf" eigetragen werden. Bei den Bezeichnungen in den eckigen Klammern sind nur Groß- und Kleinbuchstaben sowie Zahlen und "_" erlaubt. Ansonsten keine Sonderzeichen!!!

## Datei "logic.conf"
```
   [logik1]
     filename = logik1-skript.py
     #crontab = sunrise
     #watch_item = some.item

   [logik2]
     filename = logik2-skript.py
     ...
```

### Attribut `filename`

Das Skript welches die Implementierung der Logik enthält wird in diesem Attribut referenziert. Dabei ist zu beachten, daß nicht der komplette Pfad angegeben werden muss, sondern lediglich der Namen der Skript-Datei. Der komplette Pfad wird automatisch gebildet indem der Pfad zum Logiken-Verzeichnis vorangestellt wird.

### Attribut `crontab`

Legt fest wann die Logik zeitgesteuert ausgeführt werden soll. Details über mögliche Werte finden sich [[hier|Items#attribut-crontab]].


### Attribut `watch_item`

Konfiguriert die Logik-Ausführung abhängig von Item-Änderungen. Es können mehrere Items hinterlegt werden. Ändert sich der Wert eines dieser Items so wird die Logik ausgeführt. Da die Angabe auch Muster unterstützt können diese entsprechend der `sh.match_items()` angegeben werden (siehe unten).

## Logik-Skript

Das zentrale Objekt innerhalb einer Logik ist das SmartHomeNG Objekt, hier **sh** benannt. 
Mittels dieses Objektes kann auf die Items, Plugins, Scheduler und weitere Funktionen zugegriffen werden.
Um Beispielsweise auf ein Item zugreifen zu können kann man einfach schreiben **sh.< itempfad >()**, einen Wert eines Items kann man setzen in dem man in der gleichen Syntax den Wert innerhalb der Klammer übergibt **sh.< itempfad >( < Wert > )** Die Klammern sind sehr wichtig, ohne sie gibt es Fehler.

Die untenstehende Logik prüft, ob das Item **alarm.silent** **False** ist und schaltet in dem Fall dann das Item **alarm.siren** auf **EIN**
```python
# logics/alarm.py 
if not sh.alarm.silent():
    sh.alarm.siren('on')
```

Es ist möglich über alle Items eine Schleife zu starten:
```
for item in sh:
    print item
    for child_item in item:
        print child_item
```

## Verfügbare Objekte und Methoden

Neben dem SmartHomeNG Objekt **sh** gibt es noch weitere Objekte die man in einer Logik verwenden kann:

### logic

Diese Objekt gibt Zugriff auf die aktuelle Logik. Damit können Attribute der Logik während der Laufzeit von SmartHomeNG geändert werden wie z.B. crontab, cycle. Diese Änderungen überleben allerdings keinen Neustart von SmartHomeNG.

Attribute von logic:

* logic.name: gibt den Namen der Logik so wie in **logic.conf** definiert
* logic.last_time(): gibt den Zeitpunkt der vorherigen Ausführung der Logik zurück
* logic.prio: gibt die aktuelle Priorität der Logik zurück oder setzt diese neu

#### logic.disable() (version>=1.3)

Konfigurierte Logiken sind standardmäßig aktiv und werden entsprechend der Konfiguration ausgeführt. Diese Methode deaktiviert die Logik, sodass deren Ausführung unterbunden wird.

#### logic.enable() (version>=1.3)

Eine bereits deaktivierte Logik kann mit dieser Methode wieder aktiviert werden.

#### logic.trigger()

Löst die Logik zu einem späteren Zeitpunkt erneut aus

### trigger

Bietet ein Dictionary mit Informationen über das Ereignis, das die Logik ausgelöst hat:

* trigger['by'] gibt den Urheber zurück
* trigger['source'] gibt die Quelle zurück
* trigger['dest'] gibt das Ziel zurück
* trigger['value'] gibt den Wert zurück der der Logik übergeben wurde

### logger und sh.log

Das logger Objekt ist für die Erzeugung von Laufzeitinformationen wichtig. Es handelt sich dabei um die Logging Umgebung von Python. Je nach Wichtigkeit einer Meldung können folgende Methoden verwandt werden: debug, info, warning, error, critical. 
Die Logger Mitteilungen werden gespeichert. Die Konfiguration welche Details geloggt werden geschieht über die Datei **etc/logging.yaml**
Die letzten 50 Einträge können auch über **sh.log** abgerufen werden.

#### sh.now and sh.utcnow

Diese beiden Funktion geben ein Zeitobjekt mit Zeitzoneninformation zurück. Es ist möglich mit unterschiedlichen Zeitzonen zu rechnen. **sh.tzinfo()** ergibt die lokale Zeitzone und **sh.utcinfo()** die UTC Zeitzone

### sh.sun

Gibt ein Sonnenobjekt zurück. Um die Funktionen nutzen zu können, müssen geografische Länge und Breite in der Datei **etc/smarthome.conf** definiert sein. Das Sonnenobjekt kennt pos, set, rise. Damit läßt sich die Position jetzt oder in der Zukunft mit einem Offset in Minuten errechnen sowie der Auf- und Untergang mit optional vorgegebenen Winkeln.

```
# sh.sun.pos([offset]), offset in Minuten
azimut, elevation = sh.sun.pos() # ergibt die aktuelle Position
azimut, elevation = sh.sun.pos(15) # ergibt die Sonnenposition in 15 Minuten

# sh.sun.set([offset]) offset als Winkel
sunset = sh.sun.set() # ergibt den nächsten Sonnenuntergang bezogen auf UTC Zeitzone
sunset_tw = sh.sun.set(-6) # Zeitpunkt des Sonnenuntergangs wenn der Winkel -6° unter Horizont ist

# sh.sun.rise([offset]) offset als Winkel
sunrise = sh.sun.rise() # ergibt den nächsten Sonnenaufgang bezogen auf UTC Zeitzone
sunrise_tw = sh.sun.rise(-6) # Gibt den Beginn der Dämmerung an
```

### sh.moon

Das Mondobjekt hat auch genau wie die Sonne pos, set, rise. Zusätzlich gibt light(offset) einen Wert zwischen 0 - 100 zurück als Maß für die beleuchtete Fläche zum jetzigen Zeitpunkt + offset (in Minuten) 
phase(offset) gibt die Mondphase als Ganzzahl zurück mit 0 = Neumond, 4 = Vollmond, 7 = Altmond

### sh Item Methoden
#### sh.return_item(path)

Gibt das Item Objekt für den angegebenen Pfad zurück:
```python
sh.return_item('alarm.siren')
```

#### sh.return_items()

Gibt alle Items zurück

```python
for item in sh.return_items():     
   logger.info(item.id())
```   
####  sh.match_items(regex)

Gibt alle Items zurück, bei denen ein Test des "regex" Ausdruckes (Wildcard-Suche) auf den Itempfade wahr ergibt. Zu weiteren Einschränkung kann auf das Vorhandensein eines Attributes geprüft sowie auf deren Wert.

```
for item in sh.match_items('*.licht'):      # Wählt alle Items aus, deren Pfadname mit licht endet
    logger.info(item.id()) 

for item in sh.match_items('*.licht:blau'): # Wählt alle Items aus, deren Pfadname mit licht endet und die ein Attribut 'blau' besitzen
    logger.info(item.id())

for item in sh.match_items('*.licht:blau[100]'): # Wählt alle Items aus, deren Pfadname mit licht endet und die ein Attribut 'blau' besitzen mit dem Wert 100
    logger.info(item.id())

```

#### sh.find_items(configattribute)

Gibt alle Items zurück, die ein Attribut besitzen wie in configattribute übergeben.
```
for item in sh.find_items('sonderlocke'):    # findet alle Items die ein Attribut 'sonderlocke' besitzen
    logger.info(item.id())
```
#### find_children(parentitem, configattribute):

Gibt alle Kinditems zurück, die ein Attribut besitzen wie in configattribute übergeben.

### sh.scheduler

#### sh.scheduler.change()

Mit dieser Methode kann die Laufzeiteigenschaft einer Logik verändert werden: `sh.scheduler.change('Wecker', active=False)` setzt die Logik ‘Wecker’ auf inaktiv. Zusätzlich kann noch **cron** und **cycle** angepasst werden.

#### sh.scheduler.trigger()
Damit kann aus einer Logik heraus eine andere Logik aufgerufen werden:

`sh.scheduler.trigger('logic_name', by=logic.name, source='text', dt=sh.now())`
- logic_name: Name der anderen, aufzurufenden Logik.
- source (optional): Eine weitere Quellenangabe zum Auslöser des Aufrufes.

###sh.tools

Die folgenden Funktionen stellen nützliche Werkzeuge bereit:

#### sh.tools.ping('hostname')

An **ping** en eines Computer. Gibt **True** zurück, wenn der Computer antwortet, anderenfalls **False**

#### sh.tools.dewpoint( temp, hum)

Berechnet den Taupunkt für die gegebene Temperatur und Feuchtigkeit.

#### sh.tools.fetch_url( URL, user, pass, timeout=4)

Lädt eine Webseite von der angegebenen URL und gibt sie als String zurück. Wenn die Funktion fehlschlägt, liefert sie **False**. user, pass und timeout sind optional

#### sh.tools.dt2ts(dt)

Wandelt ein datetime Object um in einen Unix Zeitstempel.

#### sh.tools.dt2js(dt)

Wandelt ein datetime Object um in einen JSON Zeitstempel.

####sh.tools.rel2abs(temp, hum)

Wandelt die relative Feuchtigkeit in absolute Feuchtigkeit um

## Loaded modules

In der Laufzeitumgebung der Logik sind folgende Python Module geladen:

*   sys
*   os
*   time
*   datetime
*   ephem
*   random
*   Queue
*   subprocess

## Systemitems
[[env-Variablen|env]]

## Weiterführende Informationen
* [[Beispiellogiken|Logik-Beispiele]]
* [[Logik-Programmierung mit Eclipse und Remote Debug auf SmartHomeNG|Logik-Programmierung-mit-Eclipse-und-Remote-Debug-auf-SmartHomeNG]]