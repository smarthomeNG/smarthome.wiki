
# Übersicht

Das einfachste Item ist eines nur mit dem Itemnamen:

```
# myitem.conf
[One]
```
Für den Itemnamen sollten nur die Zeichen A-Z und a-z verwendet werden. Ein Unterstrich oder eine Ziffer kann innerhalb des Itemnamens vorkommen. Einen Itemname wie `[1w_Bus]`, `[42]` oder `[_Bus]` sollte man nicht machen. ACHTUNG: Itemnamen sind Groß-/Kleinschreib-sensitiv.

Items können Hierarchisch aufgebaut sein, ein Item kann Kinder Items haben, die ihrerseits wiederum Kinderitems haben. Zur Kennzeichnung der Hierarchieebene werden eckige Klammern um den Itemnamen gesetzt. Dabei werden Kinderitems aber immer mit ihrem vollen Pfad angesprochen. Beispiel:

```
# myitem.conf
[Opa]
   [[Papa]]
      [[[Kind]]]
```

Die richtige Referenzierung der Items wäre hier **Opa**, **Opa.Papa** und **Opa.Papa.Kind**

So wie die Items oben stehen, erfüllen Sie noch keine Funktion außer einer gewissen Gliederung. Aus diesem Grund kann man den Items Attribute zuweisen. 

## Attribute 

Attribute eines Items werden in der Konfigurationsdatei in der Form 

    <Attribut-Name> = <Attribut-Wert>
 
angegeben. Als Attribut Wert wird alles bis zum Zeilenende oder bis zum Beginn eines Kommentars (`#`) angenommen. Aktuell können Attributs also nur einzeilig in der Konfigurationsdatei sein. (Ab dem Release 1.3 werden mehrzeilige Attribute unterstützt werden.)

## Standard Attribute

In SmartHomeNG werden eine Reihe von Standard Attributen unterstützt. Diese sind in der folgenden Liste aufgeführt. Zusätzlich können Plugins Attribute definieren. Die Bedeutung und Verwendung dieser Attribute ist in der Dokumentation des jeweiligen Plugins nachzulesen.

|Attribut|Beschreibung|
| ---     | :--- |
|    type| Um Werte zu speichern, muss ein Typ vorgegeben werden. Unterstützte Typen sind bool, num, str, list, dict, foo, scene (siehe Tabelle unten)
|   name | ein optionaler Name für das Item
|   remark | ein optionaler Kommentar für das Item. Es ist sinnvoll Kommentare zu einem Item als **`remark`** Attribut zu erfassen und nicht als Kommentar (**`#`**) in die Konfigurationsdatei zu schreiben. Dadurch können Kommentare bei einer kommenden Umstellung des Formates der Konfigurationsdateien automatisch konvertiert werden.
|    value | Ein optionaler Startwert für dieses Item
|    cache| Wenn 'On', dann wird der Wert des Items zwischengespeichert und beim erneuten Start von SmartHomeNG wird der alte Wert aus dem Zwischenspeicher geladen (vergleichbar mit dem Permanentspeicher vom HS)
|   enforce_updates| Wenn 'On' führt jede Wertzuweisung ans Item dazu, das abhängige Logiken und item Evaluationen getriggert werden
|   threshold| legt einen Schwellwert oder einen Schwellwertbereich fest., z.B. 21.4|25.0 der eine Logik triggert, wenn der Wert höher als 25.0 or niedriger als 21.4 ist. Es kann auch ein einzelner Wert notiert werden
|    eval | eval legt einen Ausdruck fest, nach dem der Wert des Items berechnet wird. Mit eval_trigger wird festgelegt, wann eine (Neu)berechnung erfolgt (siehe Beschreibung unten)
|    eval_trigger| Liste von Items, bei deren Veränderung eine Neuberechnung der in eval definierten Formel erfolgen soll (siehe Beschreibung unten)
|    crontab| Die Evaluierung des Items findet zu angegebenen Zeitpunkten statt (siehe Beschreibung unten)
|    cycle| Definiert ein regelmäßiges Aufrufen des Items (und damit der verknüpften Logik oder Eval-Funktion). cycle = 10 ruft das Itemm alle 10 Sekunden auf. cycle = 10 = 0 setzt zudem den Wert immer auf 0. Hierbei sollte das enforce_updates Attribut auf On stehen.
|    autotimer | setzt den Wert des Items nach einer Zeitspanne auf einen bestimmten Wert. 'autotimer = 5m = 0' setzt nach 5 Minuten den Wert des Items auf 0

## Attribut `type`
|type|Beschreibung|
| ---     | :--- |
| bool| Ein Wahrheitswert (on, 1, True or off, 0, False). Intern wird **True** und **False** benutzt, z.B. **if sh.item()**
| num| Eine Zahl (Ganzzahl oder Fließkomma)
| str| Eine Zeichenkette
| list| Eine Liste/Array von Werten, findet bei bestimmten KNX Datenpunkten Anwendung
| dict| Ein Python Dictionary
| foo| allgemeiner Typ, der nirgendwo hineinpasst
| scene| Spezialtyp für Szenen

## Attribut `eval`
Wenn ein Item einen neuen Wert zugewiesen bekommen soll (z.B. via KNX oder Logik), wird der neue Wert zunächst in **value** zwischengespeichert. Wenn ein Attribut **eval** existiert, so wird der Ausdruck hinter **eval = ...** ausgeführt und das Ergebnis dieses Ausdrucks als neuer Wert ins Item übernommen.
Sollten alter und neuer Wert des Items unterschiedlich sein oder ist das Attribut **enforce_updates** vorhanden und auf **True** gesetzt, dann werden abhängige Logiken getriggert. 

Im folgenden Beispiel liefert ein Sensor die Temperatur in Fahrenheit. Das Item soll aber die Temperatur in °Celsius speichern. 

```
# items/sensor.conf
[Temperatur]
    # Formel (°F  -  32)  x  5/9 = °C
    type = num
    eval = (value - 32 ) * 5 / 9  # Aus 68°F werden somit 20°C
```

Das Eval Attribut kann auch bis zu einem gewissen Grad Logiken beinhalten. Wichtig ist, dass bei der Angabe eines if auch ein else implementiert sein muss. Außerdem ist dem Item ein ***sh.*** voran zu setzen. Die () Klammern hinter dem Item sind nötig, um den Item-Wert abzufragen.

```
# items/sensor.conf
[Temperatur]
    [[Trigger]]
        # Wird wahr, wenn die Temperatur über 20 Grad wird und falsch, wenn nicht.
        type = bool
        eval = 1 if sh.Temperatur() > 20 else 0
        eval_trigger = Temperatur
```

Weiters ist es möglich, direkt die Werte der eval_trigger im eval entsprechend auszuwerten:

sum: Errechnet die Summe aller eval_trigger Items.

avg: Errechnet den Mittelwert aller eval_trigger Items.

and: Setzt den Wert des Items auf True, wenn alle eval_triggers Items True sind.

or: Setzt den Wert des Items auf True, wenn eines der eval_triggers Items True sind.

Beispiel:
```
# items/sensor.conf
[Raum]
    [[Temperatur]]
        type = num
        name = average temperature
        eval = avg
        eval_trigger = room_a.temp | room_b.temp
    [[Praesenz]]
        type = bool
        name = movement in on the rooms
        eval = or
        eval_trigger = room_a.presence | room_b.presence
```
## Attribut `eval_trigger`

Das Attribut eval_trigger legt eine Abhängigkeit von anderen Items fest. Sobald sich diese im Wert ändern, wird eine Neuberechnung gestartet. Das obige Beispiel könnte so erweitert werden:

```
# items/sensor.conf
[TemperaturFahrenheit]
    type = num
[TemperaturCelsius]
    # Formel (°F  -  32)  x  5/9 = °C
    type = num
    eval = (sh.TemperaturFahrenheit() - 32 ) * 5 / 9  # Aus 68°F werden somit 20°C
    eval_trigger = TemperaturFahrenheit
```

Hier gibt es nun ein Attribut **eval_trigger** mit dem Item Namen **TemperaturFahrenheit**. Sobald sich dieses Item ändert, wird auch der Wert von **TemperaturCelsius** neu berechnet.

Im Attribut **eval_trigger** kann eine Liste mehrerer Items angegeben werden. Die Items müssen jeweils durch ein '|' voneinander getrennt werden. Der Ausdruck unter **eval** wird neu berechnet, wenn sich eines dieser Items verändert. Die Items können auch mit einem Stern generalisiert werden. Temperatur.* bedeutet, dass alle Kinderitems des Temperatur-Items zum Evaluieren des Items führen. Oder *.Trigger sorgt dafür, dass das Item durch alle Kind-Items mit dem Namen "Trigger" aktualisiert werden kann, also z.B. durch Temperatur.Trigger, Licht.OG.Trigger, etc.

## Attribut `crontab`
Das Item wird zum Start von SmarthomeNG aktualisiert und triggert dadurch unter Umständen eine zugewiesene Logik:
```
crontab = init
```

Das Item soll zu bestimmten Zeitpunkten aktualisiert werden:
```
crontab = Minute Stunde Tag Wochentag
```
Minute: eine einzelne Zahl zwischen 0 und 59; eine Liste mit Kommas oder * (jede Minute)
Stunde: eine einzelne Zahl zwischen 0 und 12; eine Liste mit Kommas oder * (jede Stunde)
Tag: eine einzelne Zahl zwischen 0 und 28; eine Liste mit Kommas oder * (jeden Tag)
Wochentag: eine einzelne Zahl zwischen 0 und 6 (0=Montag, 6=Sonntag); eine Liste mit Kommas oder * (jeden Tag)

Das Item soll zu einem bestimmten Sonnenstand aktualisiert werden:
```
crontab = sunrise-10m
crontab = sunset+6
crontab = sunset
```
sunset = Sonnenuntergang

sunrise = Sonnenaufgang

Wird eine Addition oder Subtraktion hinzugefügt, ändert dies den Zeitpunkt der Evaluierung auf zwei Arten: Zahl mit m (10m) definiert einen Offset in Minuten. Ohne m bedeutet die Zahl, dass der Offset auf die angegebenen Grad am Horizont (Altitude der Sonne) gesetzt wird.

Sämtliche Optionen können durch '|' kombiniert werden. Durch Anhängen eines weiteren '=' wird der aufzurufenden Logik der entsprechende Wert mitgesendet. Das Beispiel setzt den Wert des Items täglich um Mitternacht auf 20:
```
crontab = 0 0 * * = 20
```

Zudem können durch Einsatz von Größer/Kleiner-Zeichen Grenzen für die Ausführung gesetzt werden:
```
crontab = 17:00<sunset  # zum Sonnenuntergang, aber nicht vor 17:00 Uhr
crontab = sunset<20:00  # zum Sonnenuntergang, aber nicht nach 20:00 Uhr
crontab = 17:00<sunset<20:00  # zum Sonnenuntergang, zwischen 17:00 und 20:00 Uhr
```

## env-Items
"env" steht für "Environment" (=Umgebung).
Die env-Items sind intern von SmarthomeNG zur Verfügung gestellte Standard-Items. Mit deren Hilfe können sehr einfach interne Zustände abgefragt und diese dann für die eigenen Items oder Logiken verwendet werden.
Beispielsweise kann man damit die Zustände Tag/Nacht, oder den aktuellen Sonnenstand sehr einfach abfragen. 
 
[[Standard env-Items (System-, Umgebungs- und Ortswerte)|env]]

[[Beispiel für Nutzung der Items "env.location.day" und "env.location.night|Tag-Nacht-Items]]

## Kommentare
In den Konfigurationsdateien können Kommentare angegeben werden. Kommentare beginnen mit einem `#`. Beim Einlesen der Konfigurationsdateien in SmartHomeNG werden die Zeilen nur bis zum `#`-Zeichen eingelesen. Der Rest der Zeile wird als Kommentar verworfen.

Kommentare sollten unter der Item Definition stehen, um sicher dem Item zugeordnet werden zu können.

Beispiel:
```
# myitem.conf
[Opa]
   [[Mamma]]

   # Zu welchem Item gehört dieser Kommentar?
   [[Papa]]
      [[[Kind]]]
```

Aufgrund der Leerzeile hinter `[[Mamma]]` kann man annehmen, dass der Kommentar zu `[[Papa]]`gehört. Sicher ist das jedoch nicht. Deutlicher (und interpretierbar durch Programme) ist es, wenn man den Kommentar (wenn er zu `[[Papa]]` gehört) so schreibt:
```
# myitem.conf
[Opa]
   [[Mamma]]

   [[Papa]]
      # Dieser Kommentar gehört zum Item Papa
      [[[Kind]]]
```


## Weiterführende Links

[[Häufige Fehler|Items_FAQ]]