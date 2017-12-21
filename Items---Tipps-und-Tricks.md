# **Diese Wiki Seite ist veraltet** 

### Diese Seite wird nicht mehr weiter gepflegt

Die Dokumentation unter www.smarthomeNG.de enthält eine Liste mit den gleichen Informationen, die beim
bau der Dokumentation automatisch aus den Metadaten der Plugins erzeugt wird. Dadurch wird die Liste bei 
jedem Bau der Dokumentation automatisch aktualisiert.

Die Anwender Dokumentation unter https://www.smarthomeNG.de/user enthält eine Plugin Übersicht in deutscher Sprache, während die Entwickler Dokumentation unter https://www.smarthomeNG.de/developer die selbe Übersicht in englischer Sprache enthält.
#### &nbsp;


# Tipps und Tricks

## Invertieren eines Item Wertes

### Aufgabenstellung

Es geht um einen Reed-Kontakt am Fenster, der über einen 1-Wire Multi-I/O-Sensor per 1-Wire-Plugin abgefragt und auf den KNX-Bus gesendet wird.

Leider sind die Werte vertauscht, 0 soll 1 sein und umgekehrt, ein geschlossenes Fenster wird geöffnet angezeigt und umgekehrt.

### Lösung

Ein `eval:` Attribut zum Item hinzufügen. `eval = not value` Value ist der Wert, der vom KNX Bus gelesen wird, der eval Ausdruck verändert diesen Wert, bevor er in das Item geschrieben wird. Damit wird dann der invertierte Wert auf den KNX Bus geschrieben.

```yaml
OW:
    Fenster:
        EsszimmerLinks:
            type: bool
            visu_acl: rw
            ow_addr: 3A.CBF713000000
            ow_sensor: IB
            knx_dpt: 1
            knx_send: 2/1/82
            knx_reply: 2/1/82
            eval: not value
```

## Item Strukturen bequem kopieren mit Hilfe relativer Item Adressierung

### Aufgabenstellung

Es sollen Fensterkontakte ausgewertet werden (zwei Kontakte je Fenster oder z.B. Hoppe Fenstergriffe). Hierbei ergeben zwei Kontakte drei sinnvolle Stati (verschlossen, gekippt, offen). Die Auswertung setzt die Informationen der zwei Kontakte auf eigene Items für die drei Stati um.

Diese Lösung soll mit möglichst wenig Aufwand für alle Fenster des Objekts kopiert werden. Mit normaler (absoluter) Item Adressierung kann das folgendermaßen gelöst werden:

```yaml
Test:
    Buero:
        Reed1:
            type: num
            knx_dpt: 1
            knx_cache: 4/1/5
            visu_acl: rw

        Reed2:
            type: num
            knx_dpt: 1
            knx_cache: 4/1/6
            visu_acl: rw

        zu:
            type: bool
            enforce_updates: yes
            eval: True if sh.Test.Buero.Reed1() == 1 and sh.Test.Buero.Reed2() == 1 else False
            eval_trigger:
              - Test.Buero.Reed1
              - Test.Buero.Reed2

        gekippt:
            type: bool
            enforce_updates: yes
            eval: True if sh.Test.Buero.Reed1() == 0 and sh.Test.Buero.Reed2() == 1 else False
            eval_trigger:
              - Test.Buero.Reed1
              - Test.Buero.Reed2

        offen:
            type: bool
            enforce_updates: yes
            eval: True if sh.Test.Buero.Reed1() == 0 and sh.Test.Buero.Reed2() == 0 else False
            eval_trigger:
              - Test.Buero.Reed1
              - Test.Buero.Reed2
```

Wenn dieser Block für weitere Fenster kopiert wird, muss jedoch außer der Anpassung der Adressen für `Reed1` und `Reed2` auch noch `Buero` an diversen Stellen ersetzt werden, was einen gewissen Aufwand erfordert und auch noch fehlerträchtig ist.

### Lösung

Mit relativer Item Adressierung kann das einfacher gelöst werden. Dann müssen nach dem Kopieren des Blocks nur noch die Adressen für `Reed1` und `Reed2` angepasst werden:

```yaml
Test:
    Buero:
        Reed1:
            type: num
            knx_dpt: 1
            knx_cache: 4/1/5
            visu_acl: rw

        Reed2:
            type: num
            knx_dpt: 1
            knx_cache: 4/1/6
            visu_acl: rw

        zu:
            type: bool
            enforce_updates: yes
            eval: True if sh...Reed1() == 1 and sh...Reed2() == 1 else False
            eval_trigger:
              - ..Reed1
              - ..Reed2

        gekippt:
            type: bool
            enforce_updates: yes
            eval: True if sh...Reed1() == 0 and sh...Reed2() == 1 else False
            eval_trigger:
              - ..Reed1
              - ..Reed2

        offen:
            type: bool
            enforce_updates: yes
            eval: True if sh...Reed1() == 0 and sh...Reed2() == 0 else False
            eval_trigger:
              - ..Reed1
              - ..Reed2
```

`..<item>` referenziert hierbei ein sister-Item. Es ist darauf zu achten, dass dort wo Items über `sh.<item>()` angesprochen werden (wie im `eval` Attribut) dann drei statt der erwarteten zwei Punkte stehen.

Ausführliche Informationen zur relativen Item Adressierung sind auf der Wiki Seite [Relative Item Referenzen](https://github.com/smarthomeNG/smarthome/wiki/Items:-Relative-Item-Referenzen) zu finden.

