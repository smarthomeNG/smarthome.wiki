# Relative Item Referenzen (ab Release 1.3)

**Ab Release 1.3** von SmartHomeNG werden relative Item Referenzen unterstützt.

Damit können in **`eval`** und in **`eval_trigger`** Attributen von Items andere Items referenziert werden ohne den vollständigen Item-Pfad anzugeben. Das ist besonders hilfreich, wenn man Item Strukturen hat, die man mehrfach kopieren möchte, da man dann die entsprechenden **`eval`** und **`eval_trigger`** Einträge nicht jedes mal anpassen muss.

Relative Referenzen vermindern auch die Fehleranfälligkeit, da man Items, die auf höheren Ebenen in den Pfadangaben vorkommen umbenennen kann ohne alle **`eval`** und in **`eval_trigger`** Attribute zu kontrollieren/anzupassen.

Die relativen Referenzen werden beim Start von SmartHomeNG zu absoluten Item-Pfaden aufgelöst, so dass ich zur Laufzeit keine Unterschiede ergeben, unabhängig davon ob die Items in den Konfigurationsdateien durch relative oder absolute Referenzen angegeben wurden.

Für Plugins die in ihren Item Attributen relative Item-Pfad Angaben verwenden wollen, steht eine Methode zur Verfügung, um dieses zu unterstützen. Dazu muss nur in der **`parse_item`** Methode des Plugins für das entsprechende Item Attribut diese Methode aufgerufen werden.

## Syntax der relativen Referenzen

- Relative Referenzen beginnen mit einem Punkt (`.`)
- Ein `.` alleine würde das Item selbst referenzieren, was für sich alleine natürlich keinen Sinn macht
- Ein Unteritem (child) wird durch `.child`referenziert
- Um Items höherer Ebenen zu referenzieren, muss für jeden Level ein ein weiterer `.`hinzugefügt werden. `..` referenziert also das Parent-Item. Um das darüber liegende Item (Grandparent) zu referenzieren, muss ein weiterer `.` hinzugefügt werden. `...` referenziert also das Grandparent-Item, usw.

Theoretisch ist jedes Item des gesamten Item Baums über eine relative Referenz adressierbar. Dieses ist jedoch schon aus Gründen der Übersichtlichkeit/Lesbarkeit nicht sinnvoll.

## Beispiele

Die folgenden Beispiele beziehen sich auf diese Item Struktur:

```
[item_tree]
    [[grandparent]]

        [[[parent]]]

            [[[[my_item]]]]
                eval_trigger = 

                [[[[[child]]]]]

                    [[[[[[grandchild]]]]]]

            [[[[sister]]]]
```

Folgende Beispiele zeigen, wie ausgehend vom Attribut **`eval_trigger`** des Items **`my_item`** andere Items referenziert werden.

| absolut | relativ  |
| ------- | --------- |
| item_tree.grandparent.parent.my_item.child | .child |
| item_tree.grandparent.parent.my_item.child.grandchild | .child.grandchild |
| item_tree.grandparent.parent | .. |
| item_tree.grandparent.parent.sister | ..sister |
| item_tree.grandparent | ... |


## Nutzung in **`eval_trigger`** und **`eval`**

Es ist darauf zu achten, dass im **`eval`** Attribut Items durch sh.*\<item\>*() angesprochen werden.

Angenommen **`my_item`** soll neu berechnet werden soll, falls **`my_item.child`** sich ändert und zwar soll **`my_item`** den dreifachen Wert von **`my_item.child`** erhalten, so würden die Attribute folgendermaßen aussehen:

```
[[[[my_item]]]]
    eval = 3 * sh..child()
    eval_trigger = .child
```

**Beachten: ** **`eval`** enthält 2 Punkte. Um das Item Objekt zu referenzieren `sh.` und `.child`für die relative Referenz. Nach dem Start von SmartHomeNG enthält das Attribut **`eval`** dann `3 * sh.item_tree.grandparent.parent.my_item.child()`.
