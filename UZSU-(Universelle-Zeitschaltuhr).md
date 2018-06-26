## Achtung: 
Nur gültig für SmartVISU 2.8. Die Version 2.9 bringt die uzsu mit, der Code zum Einbinden ist leicht abgeändert in der Version 2.9 der SmartVISU.

# Was benötigt man

*     PLUGIN
*     PLUGIN einbinden
*     VISU 
*     widget_uzsu.html, visu.js
 

## Das Plugin einbinden

Zunächst in SmartHomeNG die Voraussetzungen schaffen durch einbinden der folgenden Zeilen in die Datei ./etc/plugin.conf. Am besten am Ende der Datei einfügen:

```
[uzsu]
    class_name = UZSU
    class_path = plugins.uzsu
```

## Item anlegen

```
[eg]
    [[Treppe]]
        [[[An_Aus]]]
            name = Aktor Licht Treppe Erdgeschoss
            type = bool
            knx_dpt = 1
            visu_acl = rw
            knx_init = 15/5/3
        [[[Schaltuhr]]]
            name = Schaltuhr Treppenhaus Erdgeschoss
            type=dict
            uzsu_item=eg.Treppe.An_Aus
            cache=True
            visu_acl=rw
```

## Einbindung in SmartVISU

Die Dateien für SmartVISU können [hier](https://github.com/mworion/uzsu_widget) heruntergeladen werden. Dort ist auch beschrieben, wie es weitergeht.
