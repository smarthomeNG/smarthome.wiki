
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

## Standard Attribute

In SmartHomeNG werden eine Reihe von Standard Attributen unterstützt. Diese sind in der folgenden Liste aufgeführt. Zusätzlich können Plugins Attribute definieren. Die Bedeutung und Verwendung dieser Attribute ist in der Dokumentation des jeweiligen Plugins nachzulesen.

|Attribut|Beschreibung|
| ---     | :--- |
|    type| Um Werte zu speichern, muß ein Typ vorgegeben werden. Unterstützte Typen sind bool, num, str, list, dict, foo, scene (siehe Tabelle unten)
|    value| Ein Startwert für dieses Item
|   name| ein optionaler Name für das Item
|    cache| Wenn 'On', dann wird der Wert des Items zwischengespeichert und beim erneuten Start von SmartHomeNG wird der alte Wert aus dem Zwischenspeicher geladen (So was wie der Remanentspeicher vom HS)
|   enforce_updates| Wenn 'On' führt jede Wertzuweisung ans Item dazu, das abhängige Logiken und item Evaluationen getriggert werden
|   threshold| legt einen Schwellwert oder einen Schwellwertbereich fest., z.B. 21.4|25.0 der eine Logik triggert, wenn der Wert höher als 25.0 or niedriger als 21.4 ist. Es kann auch ein einzelner Wert notiert werden
|    eval | eval legt einen Ausdruck fest, nach dem der Wert des Items berechnet wird. Mit eval_trigger wird festgelegt, wann eine (Neu)berechnung erfolgt (siehe Beschreibung unten)
|    eval_trigger| Liste von Items, bei deren Veränderung eine Neuberechnung der in eval definierten Formel erfolgen soll (siehe Beschreibung unten)
|    crontab und cycle| todo
|    autotimer | setzt den Wert des Items nach einer Zeitspanne auf einen bestimmten Wert. 'autotimer = 5m = 0' setzt nach 5 Minuten den Wert des Items auf 0

## Attribut type
|type|Beschreibung|
| ---     | :--- |
| bool| Ein Wahrheitswert (on, 1, True or off, 0, False). Intern wird **True** und **False** benutzt, z.B. **if sh.item()**
| num| Eine Zahl (Ganzzahl oder Fließkomma)
| str| Eine Zeichenkette
| list| Eine Liste/Array von Werten, findet bei bestimmten KNX Datenpunkten Anwendung
| dict| Ein Python Dictionary
| foo| allgemeiner Typ der nirgendwo hineinpasst
| scene| Spezialtyp für Szenen

## Attribut eval
Wenn ein Item einen neue Wert zugewiesen bekommen soll (z.B. vom KNX oder Logik) wird der neue Wert zunächst in **value** zwischengespeichert. Wenn ein Attribut **eval** existiert, so wird der Ausdruck hinter **eval = ...** ausgeführt und das Ergebnis dieses Ausdrucks als neuer Wert ins Item übernommen.
Sollten alter und neuer Wert des Items unterschiedlich sein oder ist das Attribut **enforce_updates** vorhanden und auf **True** gesetzt, dann werden abhängige Logiken getriggert. 

Im folgenden Beispiel liefert ein Sensor die Temperatur in Fahrenheit. Das Item soll aber die Temperatur in °Celsius speichern. 

```
# items/sensor.conf
[Temperatur]
    # Formel (°F  -  32)  x  5/9 = °C
    type = num
    eval = (value - 32 ) * 5 / 9  # Aus 68°F werden somit 20°C
```

## Attribut eval_trigger

Das Attribut eval_trigger legt eine Abhängigkeit von anderen Items fest. Sobald sich diese im Wert ändern, wird eine Neuberechnung gestartet. Das obige Beispiel erweitert könnte sein:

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

Im Attribut **eval_trigger** kann eine Liste mehrerer Items angegeben werden. Die Items müssen jeweils durch ein '|' voneinander getrennt werden. Der Ausdruck unter **eval** wird neu berechnet, wenn sich eines dieser Items verändert.

## env-Items
"env" steht für "Environment" (=Umgebung).
Die env-Items sind intern von SmarthomeNG zur Verfügung gestellte Standard-Items. Mit deren Hilfe können sehr einfach interne Zustände abgefragt und diese dann für die eigenen Items oder Logiken verwendet werden.
Beispielsweise kann man damit beispielsweise ob es Tag oder Nacht ist, oder den aktuellen Sonnenstand sehr einfach abfragen.  
### [[Standard env-Items (System-, Umgebungs- und Ortswerte)|env]]
### [Beispiel für Nutzung der Items "env.location.day" und "env.location.night](https://github.com/smarthomeNG/smarthome/wiki/Tag--Nacht-Items)

## Weiterführende Links
### [[Häufige Fehler|Items_FAQ]]