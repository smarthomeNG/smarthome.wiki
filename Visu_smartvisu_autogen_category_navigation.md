# Generierung einer Konfigurations-Navigation

## Möglichkeiten

Das folgende Beispiel zeigt die Möglichkeiten zum generieren einer Kategorie Navigation. Die Kategorie Navigation wird durch anklicken des Hand-Symbols in der Titelzeile der smartVISU aktiviert.

<img src="https://github.com/smarthomeNG/smarthome/blob/develop/plugins/visu_smartvisu/screenshots/category_nav.jpg" width="350">


Am Beispiel der obigen Konfigurations-Navigation zeigt die nachfolgende Konfig-Datei, wie die Navigation konfiguriert wird:

```
[config]
    [[konfiguration]]
        name = Konfiguration
        sv_page = category
        sv_img = control_all_on_off.png

    [[beschattung]]
        name = Beschattung
        sv_page = category
        sv_img = fts_shutter_40.png

    [[beleuchtung]]
        name = Beleuchtungsautomatik
        sv_page = category
        sv_img = light_light_dim_00.png

```

``sv_page`` ist zum generieren eines Eintrages für die Konfigurations-Navigation auf den Seitentyp **``category``** einzustellen. 

### Weitere Seiten

- [Zurück zur Seite **smartVISU Autogeneration in Release v1.2**](https://github.com/smarthomeNG/smarthome/wiki/Visu_smartvisu_autogen_in_v1.2)

- [Zurück zur Hauptseite **Visu Unterstützung in Release 1.2**](https://github.com/smarthomeNG/smarthome/wiki/Visu_Unterstützung_in_v1.2)