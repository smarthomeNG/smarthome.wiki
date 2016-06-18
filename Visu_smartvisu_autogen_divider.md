# Anzeige von Trennern in der Navigation

## Möglichkeiten

Das folgende Beispiel zeigt die Möglichkeiten zur Anzeige von Trennern in der Navigation. Zwischen den Navigationseinträgen können mehrere Trenner angezeigt werden. Das Beispiel zeigt nicht die Raum-Navigation, sondern die Navigation auf der Konfigurationsseite.

<img src="https://github.com/smarthomeNG/smarthome/blob/develop/plugins/visu_smartvisu/screenshots/divider.jpg" width="350">

Das Beispiel zeigt folgende Trenner: 
- Tests
- Kategorien

Am Beispiel des Trenners **``Tests``** zeigt die folgende Konfiguration, wie Trenner konfiguriert werden:

```
[config]
    [[verteilung]]
        name = Verteilung
        sv_page = category
        sv_img = measure_current.png

    [[seperator_test]]
        name = Tests
        sv_page = cat_seperator

    [[fritzboxen]]
        name = Fritzboxen
        sv_page = category
        sv_img = it_router.png

```

``sv_page`` ist zum generieren eines Trenners auf einen speziellen Seitentyp einzustellen. 
- Wenn ein Trenner in die normale Raumnavigation eingefügt werden soll, so muss **``sv_page = seperator``** angegeben werden.
- Wenn ein Trenner in die Konfigurationsnavigation eingefügt werden soll, so muss **``sv_page = cat_seperator``** angegeben werden.

### Weitere Seiten

- [Zurück zur Seite **smartVISU Autogeneration in Release v1.2**](https://github.com/smarthomeNG/smarthome/wiki/Visu_smartvisu_autogen_in_v1.2)

- [Zurück zur Hauptseite **Visu Unterstützung in Release 1.2**](https://github.com/smarthomeNG/smarthome/wiki/Visu_Unterstützung_in_v1.2)