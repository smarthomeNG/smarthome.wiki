
# Übersicht

Das einfachste Item ist eines nur mit dem Itemnamen:

```
# myitem.conf
[One]
```

Items können Hierarchisch aufgebaut sein, ein Item kann Kinder Items haben, die ihrerseits wiederum Kinderitems haben. Zur Kennzeichnung der Hierarchieebene werden eckige Klammern um den Itemnamen gesetzt. Dabei werden Kinderitems aber immer mit ihrem vollen Pfad angesprochen. Beispiel:

```
# myitem.conf
[Opa]
   [[Papa]]
      [[[Kind]]]
```

Die richtige Referenzierung der Items wäre hier **Opa**, **Opa.Papa** und **Opa.Papa.Kind**

So wie die Items oben stehen, erfüllen Sie noch keine Funktion außer einer gewissen Gliederung. Aus diesem Grund kann man den Items Attribute zuweisen. 

|Attribut|Beschreibung|
| ---     | :--- |
|    type| Um Werte zu speichern, muß ein Typ vorgegeben werden. Unterstützte Typen sind bool, num, str
|    value| Ein Startwert für dieses Item
|   name| ein optionaler Name für das Item
|    cache| Wenn 'On', dann wird der Wert des Items zwischengespeichert und beim erneuten Start von SmarthomeNG wird der alte Wert aus dem Zwischenspeicher geladen (So was wie der Remanentspeicher vom HS)
|   enforce_updates| Wenn 'On' führt jede Wertzuweisung ans Item dazu, das abhängige Logiken und item Evaluationen getriggert werden
|   threshold| legt einen Schwellwert oder einen Schwellwertbereich fest., z.B. 21.4|25.0 der eine Logik triggert, wenn der Wert höher als 25.0 or niedriger als 21.4 ist. Es kann auch ein einzelner Wert notiert werden
|    eval und eval_trigger| todo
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

### [[Items erstellen|Items_Create]]

### [[Standardattribute von Items im Detail|Items_Attributes]]

### [[Items und Plugins|Items_Plugins]]

### [[Standard env-Items (System-, Umgebungs- und Ortswerte)|env]]

### [[Häufige Fehler|Items_FAQ]]