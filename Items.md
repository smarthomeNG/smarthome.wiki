# **Diese Wiki Seite ist veraltet** 

### Diese Seite wird nicht mehr weiter gepflegt

#### Die aktuellen Informationen sind in der SmartHomeNG Anwenderdokumentation unter
#### https://www.smarthomeNG.de bzw. https://www.smarthomeNG.de/user zu finden.
#### &nbsp;


# Übersicht

Das einfachste Item ist eines nur mit dem Itemnamen:

```
# myitem.conf
[One]
```

```yaml
# myitem.yaml
One:
```

Für den Itemnamen sollten nur die Zeichen **A-Z** und **a-z** verwendet werden. Ein **Unterstrich** oder eine Ziffer **0-9** kann _innerhalb_ des Itemnamens vorkommen. 
Einen Itemname wie `[1w_Bus]`, `[42]` oder `[_Bus]` sollte man nicht erstellen.

**ACHTUNG**: Bei Items wird zwischen Groß- und Kleinschreibung unterschieden.

Items können Hierarchisch aufgebaut sein, ein Item kann Kinder Items haben, die ihrerseits wiederum Kinderitems haben. Zur Kennzeichnung der Hierarchieebene werden eckige Klammern um den Itemnamen gesetzt. Dabei werden Kinderitems aber immer mit ihrem vollen Pfad angesprochen. Beispiel:

```
# myitem.conf
[Opa]
   [[Papa]]
      [[[Kind]]]
```

```yaml
# myitem.yaml
Opa:
   Papa:
      Kind:
```

Die richtige Referenzierung der Items wäre hier **Opa**, **Opa.Papa** und **Opa.Papa.Kind**

So wie die Items oben stehen, erfüllen Sie noch keine Funktion außer einer gewissen Gliederung. Aus diesem Grund kann man den Items Attribute zuweisen. 

## Namensvergabe

Bei der Wahl von Itemnamen ist folgendes zu beachten:

Plugin-Instanzen und Items der obersten Ebene (Top-Level) teilen sich den Namensraum. Es sollte vermieden werden, Top-Level Items einen Namen zu geben, der in **etc/plugin.yaml** (bzw. **etc/plugin.conf**) bereits für eine Plugin-Instanz gewählt wurde. Dieses kann zu unvorhergesehenen Problemen führen. (z.B.: Wenn ein Plugin Funktionen implementiert hat, wird dies beim Aufruf dieser Funktionen zu Problemen führen, da SmartHomeNG dann versucht auf eine (nicht existierende) Methode des Items zuzugreifen, statt auf das Plugin.)

## Attribute 

Attribute eines Items werden in der Konfigurationsdatei in der Form 

    <Attribut-Name> = <Attribut-Wert>
 
angegeben. Als Attribut Wert wird alles bis zum Zeilenende oder bis zum Beginn eines Kommentars (`#`) angenommen. Aktuell können Attributs also nur einzeilig in der Konfigurationsdatei sein. (Ab dem Release 1.3 werden mehrzeilige Attribute unterstützt werden.)

**Bitte beachten**:  ***Ab SmartHomeNG v1.3*** wir ein neues Dateiformat für Konfigurationsdateien eingeführt. Das bisherige Format der Konfigurationsdateien wird vorerst weiter unterstützt. [Informationen zum neuen Dateiformat](https://github.com/smarthomeNG/smarthome/wiki/Configuration-Files) finden Sie [hier](https://github.com/smarthomeNG/smarthome/wiki/Configuration-Files).

## Standard Attribute

In SmartHomeNG werden eine Reihe von Standard Attributen unterstützt. Diese sind in der folgenden Liste aufgeführt. Zusätzlich können Plugins Attribute definieren. Die Bedeutung und Verwendung dieser Attribute ist in der Dokumentation des jeweiligen Plugins nachzulesen.

|Attribut|Beschreibung|
| ---     | :--- |
|    [type](#attribut-type)| Um Werte zu speichern, muss ein Typ vorgegeben werden. Unterstützte Typen sind bool, num, str, list, dict, foo, scene (siehe Tabelle unten)
|   name | ein optionaler Name für das Item
|   remark | ein optionaler Kommentar für das Item. Es ist sinnvoll Kommentare zu einem Item als **`remark`** Attribut zu erfassen und nicht als Kommentar (**`#`**) in die Konfigurationsdatei zu schreiben. Dadurch können Kommentare bei einer kommenden Umstellung des Formates der Konfigurationsdateien automatisch konvertiert werden.
|    value | Ein optionaler Startwert für dieses Item
|    cache| Wenn 'Yes', dann wird der Wert des Items zwischengespeichert und beim erneuten Start von SmartHomeNG wird der alte Wert aus dem Zwischenspeicher geladen (vergleichbar mit dem Permanentspeicher vom HS)
|   enforce_updates| Wenn das Attribut auf 'Yes' gesetzt wird, führt jede Wertzuweisung ans Item dazu, das abhängige Logiken und item Evaluationen getriggert werden, auch wenn sich der Wert des Items bei der Zuweisung nicht ändert.
|   threshold| legt einen Schwellwert oder einen Schwellwertbereich fest., z.B. 21.4|25.0 der eine Logik triggert, wenn der Wert höher als 25.0 or niedriger als 21.4 ist. Es kann auch ein einzelner Wert notiert werden
|    [eval](#attribut-eval) | eval legt einen Ausdruck fest, nach dem der Wert des Items berechnet wird. Mit eval_trigger wird festgelegt, wann eine (Neu)berechnung erfolgt (siehe Beschreibung unten)
|    [eval_trigger](#attribut-eval_trigger)| Liste von Items, bei deren Veränderung eine Neuberechnung der in eval definierten Formel erfolgen soll (siehe Beschreibung unten)
|    [crontab](#attribut-crontab)| Die Evaluierung des Items findet zu angegebenen Zeitpunkten statt (siehe Beschreibung unten)
|    [cycle](#attribut-cycle) | Definiert ein regelmäßiges Aufrufen des Items (und damit der verknüpften Logik oder Eval-Funktion). ***Ab SmartHomeNG v1.3*** werden die Konfigurationsmöglichkeiten erweitert (siehe [Beschreibung unten](#attribut-cycle)).
|    [autotimer](#attribut-autotimer) | setzt den Wert des Items nach einer Zeitspanne auf einen bestimmten Wert. ***Ab SmartHomeNG v1.3*** werden die Konfigurationsmöglichkeiten erweitert (siehe [Beschreibung unten](#attribut-autotimer)).
|    [on_update](#attribut-on_update) | Ermöglicht das setzen des Wertes anderer Items, wenn das aktuelle Item ein Update erhält (auch wenn sich der Wert des aktuellen Items dabei nicht ändert). ***Ab SmartHomeNG v1.4***
|    [on_change](#attribut-on_change) | Ermöglicht das setzen des Wertes anderer Items, wenn der Wert des aktuellen Items verändert wird. ***Ab SmartHomeNG v1.4*** 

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

```yaml
# items/sensor.yaml
Temperatur:
    # Formel (°F  -  32)  x  5/9 = °C
    type: num
    eval: (value - 32 ) * 5 / 9  # Aus 68°F werden somit 20°C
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

```yaml
# items/sensor.yaml
Temperatur:
    Trigger:
        # Wird wahr, wenn die Temperatur über 20 Grad wird und falsch, wenn nicht.
        type: bool
        eval: 1 if sh.Temperatur() > 20 else 0
        eval_trigger: Temperatur
```


Weiter ist es möglich, direkt die Werte der eval_trigger im eval entsprechend auszuwerten:

| keyword | Beschreibung |
| --- | --- |
| **sum**| Errechnet die Summe aller eval_trigger Items.
| **avg**| Errechnet den Mittelwert aller Items auf die sich eval_trigger bezieht.
| **and**| Setzt den Wert des Items auf True, wenn alle Items auf die sich eval_triggers bezieht den Wert True haben.
| **or**| Setzt den Wert des Items auf True, wenn eines der Items auf die sich eval_triggers bezieht den Wert True haben.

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

```yaml
# items/sensor.yaml
Raum:

    Temperatur:
        type: num
        name: average temperature
        eval: avg
        eval_trigger:
          - room_a.temp
          - room_b.temp

    Praesenz:
        type: bool
        name: movement in on the rooms
        eval: or
        eval_trigger:
          - room_a.presence
          - room_b.presence
```


Ab 1.3 wird das Python Modul [math](https://docs.python.org/3.4/library/math.html) bereitgestellt und es können entsprechende Funktionen genutzt werden. Beispiel:

```ini
[oneitem]
  type = num
  eval = ceil(sh.otheritem() / 60.0)
```

```yaml
oneitem:
  type: num
  eval: ceil(sh.otheritem() / 60.0)
```

Ab 1.3 können für  **eval** auch relative [Relative Item Referenzen](https://github.com/smarthomeNG/smarthome/wiki/Items:-Relative-Item-Referenzen) genutzt werden. Dann müssen Bezüge auf andere Items nicht mehr absolut angegeben werden sondern können sich relative auf andere Items beziehen.

## Attribut `eval_trigger`

Das Attribut eval_trigger legt eine Abhängigkeit von anderen Items fest. Sobald sich diese im Wert ändern, wird eine Neuberechnung gestartet. Das obige Beispiel könnte so erweitert werden:

```ini
# items/sensor.conf
[TemperaturFahrenheit]
    type = num
[TemperaturCelsius]
    # Formel (°F  -  32)  x  5/9 = °C
    type = num
    eval = (sh.TemperaturFahrenheit() - 32 ) * 5 / 9  # Aus 68°F werden somit 20°C
    eval_trigger = TemperaturFahrenheit
```

```yaml
# items/sensor.yaml
TemperaturFahrenheit:
    type: num
TemperaturCelsius:
    # Formel (°F  -  32)  x  5/9 = °C
    type: num
    eval: (sh.TemperaturFahrenheit() - 32 ) * 5 / 9  # Aus 68°F werden somit 20°C
    eval_trigger: = TemperaturFahrenheit
```



Hier gibt es nun ein Attribut **eval_trigger** mit dem Item Namen **TemperaturFahrenheit**. Sobald sich dieses Item ändert, wird auch der Wert von **TemperaturCelsius** neu berechnet.

Im Attribut **eval_trigger** kann eine Liste mehrerer Items angegeben werden. Die Items müssen für das alte *.conf Format jeweils durch ein '|' voneinander getrennt werden. In der *.yaml kann eine Liste angegeben werden (siehe oben). Der Ausdruck unter **eval** wird neu berechnet, wenn sich eines dieser Items verändert. Die Items können auch mit einem Stern generalisiert werden. Temperatur.* bedeutet, dass alle Kinderitems des Temperatur-Items zum Evaluieren des Items führen. Oder *.Trigger sorgt dafür, dass das Item durch alle Kind-Items mit dem Namen "Trigger" aktualisiert werden kann, also z.B. durch Temperatur.Trigger, Licht.OG.Trigger, etc.

Ab 1.3 können für **eval_trigger** auch relative [Relative Item Referenzen](https://github.com/smarthomeNG/smarthome/wiki/Items:-Relative-Item-Referenzen) genutzt werden. Dann müssen Bezüge auf andere Items nicht mehr absolut angegeben werden sondern können sich relative auf andere Items beziehen.


## Attribut `crontab`
Das Item wird zum Start von SmarthomeNG aktualisiert und triggert dadurch unter Umständen eine zugewiesene Logik:

```ini
crontab = init
```

```yaml
crontab: init
```

Hier kann auch zusätzlich ein Offset angegeben werden um den tatsächlichen Zeitpunkt zu verschieben:

```ini
crontab = init+10    # 10 Sekunden nach Start
```

```yaml
crontab: init+10    # 10 Sekunden nach Start
```

Das Item soll zu bestimmten Zeitpunkten aktualisiert werden:

```
crontab = Minute Stunde Tag Wochentag
```

Für jede dieser Zeiteinheiten (Minuten, Stunde, Tag, Wochentag) werden folgende Muster unterstützt (Beispiel jeweils ohne Quotes verwenden):
* eine einzelne Zahl, z.B. "8" (immer zur/zum 8. Minuten/Stunde/Tag/Wochentag)
* eine Liste von Zahlen, z.B. "0,8,16" (immer zur/zum 0., 8. und 16. Minute/Stunde/Tag/Wochentag)
* eine Wertebereich, z.B. "0-8" (immer zwischen dem/der 0. und 8. Minute/Stunde/Tag/Wochentag)
* einen Interval, z.B. "*/4" (immer alle 4 Minuten/Stunden/Tage/Wochetag)
* einen Stern, z.B. "*" (jede Mimuten/Stunde/Tag/Wochentag)

Die numerische Angabe des Wochentages wird mit 0=Montag und 6=Sonntag abgebildet!

Ausser diesem Muster wird noch ein weiteres Muster in Bezug auf den Sonnenauf- sowie Sonnenuntergang unterstützt, z.B:
* den Wert "sunrise", z.B. `crontab = sunrise` (immer zum Sonnenaufgang)
* den Wert "sunset", z.B. `crontab = sunset` (immer zum Sonnenuntergang)
* den Wert (z.B. "sunrise") und Limitierung vorher, z.B. `crontab = 06:00<sunrise` (zum Sonnenaufgang, frühestens um 6 Uhr)
* den Wert (z.B. "sunrise") und Limitierung nachher, z.B. `crontab = sunrise<06:00` (zum Sonnenaufgang, spätestens um 6 Uhr)
* den Werte (z.B. "sunset") und Limitierung vorher, z.B. `crontab = 18:00<sunset` (zum Sonnenuntergang, frühestens um 18 Uhr)
* den Werte (z.B. "sunset") und Limitierung nachher, z.B. `crontab = sunset<20:00` (zum Sonnenaufgang, spätestens um 21 Uhr)
* den Wert (z.B. "sunset") und beider Limitierungen, z.B. `crontab = 17:00<sunset<20:00` (zum Sonnenuntergang, frühestens um 17:00 und spätestens um 20:00 Uhr)
* den Wert (z.B. "sunrise") und Minuten-Offset, z.B. `crontab = sunrise+10m` (10 Minuten nach Sonnenaufgang)
* den Wert (z.B. "sunset") und Minuten-Offset, z.B. `crontab = sunset-10m` (10 Minuten vor Sonnenuntergang)
* den Wert (z.B. "sunset") und Grad-Offset, z.B. `crontab = sunset+6` (Sonnenuntergang wenn Sonne 6 Grad am Horizont (Altitude der Sonne) erreicht)

Das Item soll zu einem bestimmten Sonnenstand aktualisiert werden:

```ini
crontab = sunrise-10m
crontab = sunset+6
crontab = sunset
```

```yaml
crontab: sunrise-10m
crontab: sunset+6
crontab: sunset
```

Sämtliche Optionen können in *.conf durch '|' kombiniert werden oder in einer *.yaml durch Listenbildung erstellt. Durch Anhängen eines weiteren '=' wird der aufzurufenden Logik der entsprechende Wert mitgesendet. Das Beispiel setzt den Wert des Items täglich um Mitternacht auf 20:

```ini
crontab = 0 0 * * = 20 | sunrise
```

```yaml
crontab:
  - 0 0 * * = 20
  - sunrise
```
## Attribut `cycle`
Das Attribut definiert ein regelmäßiges Aufrufen des Items (und damit der verknüpften Logik oder Eval-Funktion). 
```ini
[item]
    cycle = 10
    enforce_updates = true
```

```yaml
item:
    cycle: 10
    enforce_updates: 'true'
```

ruft das Itemm alle 10 Sekunden auf und sorgt dadurch für das triggern von verknüpften Logiken und/oder 
Eval-Funktionen. Dazu muss `enforce_updates` auf `true`stehen, damit das Triggern erfolgt, auch wenn sich der Wert des Items nicht ändert.

```ini
[item]
    type = num
    cycle = 10 = 0
#    enforce_updates = true
```

```yaml
item:
    type: num
    cycle: 10 = 0
#    enforce_updates: true
```


setzt alle 10 Sekunden den Wert des Items auf 0. Wenn mit diesem Item Logiken und/oder Eval-Funktionen verknüpft sind, 
muss `enforce_updates` auf `true`stehen, damit das Triggern erfolgt, auch wenn sich der Wert des Items nicht ändert.

Bitte beachten: [Datentyp der Wertzuweisung](#datentyp-der-wertzuweisung)

***Ab SmartHomeNG v1.3*** werden die Konfigurationsmöglichkeiten erweitert.

Der Wert für `dauer` kann auf folgende Weise angegeben werden:

1. eine Zahl, die die Anzahl an Sekunden angibt
1. eine Zahl gefolgt von `m`, gibt die Anzahl an Minuten an
1. eine Zahl gefolgt von `s`, gibt die Anzahl an Sekunden an (alternative Schreibweise zur Variante 1)

Außerdem kann ab SmartHomeNG v1.3 der [Datentyp der Wertzuweisung](#datentyp-der-wertzuweisung) beeinflusst werden.


## Attribut `autotimer`
Das Attribut setzt den Wert des Items nach einer Zeitspanne auf einen bestimmten Wert. Der Timer beginnt zu laufen, wenn dem Item ein Wert zugewiesen wird. Wenn während der Autotimer läuft dem Item erneut ein Wert zugewiesen wird, beginnt der Timer erneut zu laufen. Damit lässt sich z.B. ein Treppenhauslicht realisieren.

```ini
[item]
    type = num
    autotimer = 5m = 0
```

```yaml
item:
    type: num
    autotimer: 5m = 0
```
setzt nach 5 Minuten den Wert des Items auf 0.

Das allgemeine Format für die Angabe des **`autotimer`** Attributs ist:

```ini
[item]
    autotimer = <dauer> = <wert>
```

```yaml
item:
    autotimer: <dauer> = <wert>
```

Der Wert für `dauer` kann auf folgende Weise angegeben werden:

1. eine Zahl, die die Anzahl an Sekunden angibt
1. eine Zahl gefolgt von `m`, gibt die Anzahl an Minuten an

Bitte beachten: [Datentyp der Wertzuweisung](#datentyp-der-wertzuweisung)

***Ab SmartHomeNG v1.3*** werden die Konfigurationsmöglichkeiten erweitert:

Alternativ zur Angabe von absoluten Werten für `dauer` und `wert`, können nun auch Items als `dauer` und/oder `wert` angegeben werden:

```
[item]
    type = num
    autotimer = sh.item.dauer() = 0
    [[dauer]]
        value = 45
```

```yaml
item:
    type: num
    autotimer: sh.item.dauer() = 0
    dauer:
        value: 45
```

setzt nach der in `item.dauer` angegebenen Dauer (hier initial 45 Sekunden) den Wert des Items auf 0. Die Angabe des Items kann auch als relative Angabe erfolgen (`sh..dauer()`)


Der Wert für `dauer` kann auf folgende Weise angegeben werden:

1. eine Zahl, die die Anzahl an Sekunden angibt
1. eine Zahl gefolgt von `m`, gibt die Anzahl an Minuten an
1. eine Zahl gefolgt von `s`, gibt die Anzahl an Sekunden an (alternative Schreibweise zur Variante 1)

Außerdem kann ab SmartHomeNG v1.3 der [Datentyp der Wertzuweisung](#datentyp-der-wertzuweisung) beeinflusst werden.


## Datentyp der Wertzuweisung
Bei der Nutzung von `autotimer`und `cycle` ist eine Besonderheit zu beachten: Unabhängig vom mit `type = ` angegebenen Datentyp erfolgt in smarthome.py und SmartHomeNG **bis v1.2** die Zuweisung **immer** als String! Das ist inkonsistent und kann zu unerwarteten Ergebnissen führen, wenn das Item in `eval`-Ausdrücken verwendet wird.

**Ab SmartHomeNG v1.3** kann alternativ die Zuweisung des Wertes in dem Datentyp erfolgen, der mit `type = ` angegebenen wurde. Das kann jedoch zu Kompatibilitätsproblemen führen, falls jemand in `eval`-Ausdrücken berücksichtigt hat, dass bisher die Wertzuweisung immer als String erfolgte. Um diese Probleme zu umgehen, kann das Verhalten (Zuweisung als String oder Zuweisung im richtigen Datentyp) angegeben werden. Die beiden Modi sind:

- `compat_1.2` - Verhalten, wie in den vorherigen Versionen von smarthome.py/SmartHomeNG
- `latest` - Zuweisung der Werte in dem Datentyp, der für das Item angegeben ist.

Aus Kompatibilitätsgründen ist der voreingestellte Modus in SmartHomeNG v1.3 `compat_1.2`.

Das Verhalten kann global für die SmartHomeNG Installation vorgegeben werden, indem der Konfigurationsdatei **etc/smarthome.yaml** der Eintrag

```yaml
assign_compatibility: latest
```

hinzugefügt wird.

Falls eine Umstellung nicht installationsweit erfolgen soll, kann der Modus bei jedem `autotimer` oder `cycle` Attribut als optionaler dritter Parameter angegeben werden. Wenn keine Angabe des Kompatibilitätsmodus erfolgt, wird die globale Voreinstellung genutzt. 

Die Angabe des Kompatibilitätsmodus erfolgt folgendermaßen:

```
[item]
    autotimer = <dauer> = <wert> = <kompatibilität>
```

Beispiel:

```ini
[item]
    type = num
    autotimer = 5m = 0 = compat_1.2

[item2]
    type = bool
    autotimer = 5m = true = latest
```

```yaml
item:
    type: num
    autotimer: 5m = 0 = compat_1.2

item2:
    type: bool
    autotimer: 5m = true = latest

```

Nach auslösen der Autotimer wird `item` der String `'0'`zugewiesen und `item2` wird der boolsche Wert `True`zugewiesen.


## Attribut `on_update`

Ermöglicht das setzen des Wertes anderer Items, wenn das aktuelle Item ein Update erhält (auch wenn sich der Wert des aktuellen Items dabei nicht ändert). ***Ab SmartHomeNG v1.4***

Der Syntax ist folgender:
```
<item> = <expression>   # wobei <expression> den selben syntax nutzt, der bereits vom eval-Attribut bekannt ist
<single expression>     # eval-Attribut bekannt ist. Wenn die zweite Form (ohne <item> = ) genutzt wird,
                        # muss die Zuweisung innerhalb der expression erfolgen: Eine <single expression> der
                        # Form `sh.<item>(<expression>)` ist äquivalent zur ersten Syntax Form.
```

- Ausdrücke (Expressions) können en selben Syntax nutzen wie das `eval` Attribut.
- Ausdrücke können relative Item Adressierungen nutzen.
- Auch die Item Angabe in `<item> = <expresseion>` kann eine relative Angabe sein.
- Zu beachten ist, dass <item> eine reine Item Pfad Angabe ist, während in einem Ausdruck (wie auch bei eval), ein Item in der Form `sh.<item>()` adressiert werden muss.
- `on_update` kann zusammen mit `eval` im selben Item genutzt werden, wobei `eval` vor `on_update` ausgeführt wird. Dadurch enthält `value` in dem `on_update` Ausdruck den aktualisierten Wert des Items. Im Gegensatz dazu enthält `value` im `eval` Ausdruck den vorangegangenen Wert des Items. Wenn im `on_update` Ausdruck auf den vorangegangenen Wert des Items zugegriffen werden soll, geht das mit der Item-Methode `prev_value()`. Um das Item selbst zu adressieren kann am einfachsten die relative Adressierung eingesetzt werden. Den vorangegangenen Wert des Items erhält man mit `sh..prev_value()`.

Beispiel:
```yaml
itemA1:
    # eine einzelne Zuweisung
    on_update: itemB = 1                  # bei jedem Update von itemA1

itemA2:
    # eine Liste mehrerer Zuweisungen
    on_update:
    - itemC = False                       # nur wenn sich der Wert von itemA ändert
    - itemD = sh.itemB()                  # 
    - itemE = sh.itemB() if value else 0  # 
    ...

itemB:
    ...

itemC:
    ...
```

Im .conf Format (deprecated) sieht das Beispiel folgendermaßen aus:
```
[itemA1]
    # eine einzelne Zuweisung
    on_update = itemB = 1                  # bei jedem Update von itemA1

[itemA2]
    # eine Liste mehrerer Zuweisungen
    on_update = itemC = False | itemD = sh.itemB() | itemE = sh.itemB() if value else 0
    ...

[itemB]
    ...

[itemC]
    ...

```

## Attribut `on_change`

Ermöglicht das setzen des Wertes anderer Items, wenn der Wert des aktuellen Items verändert wird. ***Ab SmartHomeNG v1.4*** 

Der Syntax ist äquivalent zum Attribut [on_update](#attribut-on_update)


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
```ini
# myitem.conf
[Opa]
   [[Mamma]]

   # Zu welchem Item gehört dieser Kommentar?
   [[Papa]]
      [[[Kind]]]
```

```yaml
# myitem.yaml
Opa:

    Mamma:

    # Zu welchem Item gehört dieser Kommentar?
    Papa:
        Kind: {}

```

Aufgrund der Leerzeile hinter `[[Mamma]]` kann man annehmen, dass der Kommentar zu `[[Papa]]`gehört. Sicher ist das jedoch nicht. Deutlicher (und interpretierbar durch Programme) ist es, wenn man den Kommentar (wenn er zu `[[Papa]]` gehört) so schreibt:

```ini
# myitem.conf
[Opa]
   [[Mamma]]

   [[Papa]]
      # Dieser Kommentar gehört zum Item Papa
      [[[Kind]]]
```

```yaml
# myitem.yaml
Opa:
    Mamma: 

    Papa:
        # Dieser Kommentar gehört zum Item Papa
        Kind: 
```

## Weiterführende Links

[[Häufige Fehler|Items_FAQ]]