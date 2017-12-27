### Für die auf https://www.smarthomeNG.de/user veröffentlichte Anwender Dokumentation, bitte hier Kommentare Wünsche und gefundene Fehler zur Anwender Dokumentation eintragen (auf dieser Seite):

Bearbeitete Kommentare sind auf der Seite [[Anwender Dokumentation - Kommentare (bearbeitet)]] zu finden.

## Konfiguration/Items

**Beschreibung der Items**

* In der Tabelle mit den Beschreibungen der einzelnen Attribute fehlen leider die Nötigsten wie "knx_listen", "knx_send", "knx_init", "knx_cache", "visu", "visu_acl" etc. inkl. der zugehörgen "Parameter" wie "on"/"off", "rw","r" oder "yes"/"no" und deren Funktion. Unter "Initiale Item-Konfiguration" sind zwar einfache Beispiele angeführt, eine detaillierte Beschreibung der Konfigurationsmöglchkeiten fehlt jedoch.(Boomer55, 2017-12-24)

  -> **msinn**: Die von Dir beschriebenen (angeblich fehlenden) Attribute haben in der allgemeinen Liste nichts verloren, das sie keine globalen Attribute sind, die von SmartHomeNG gehandelt werden. Es sind Plugin-spezifische Attribute und sind in der Dokumentation der jeweiligen Plugins selbstverständlich beschrieben! Das steht sogar auf der Seite explizit: 

   > Zusätzlich können Plugins Attribute definieren. Die Bedeutung und Verwendung dieser zusätzlichen Attribute ist in der Dokumentation des jeweiligen Plugins nachzulesen.

   (27.12.17)

## Kommentare


**spezieller Hinweis für YAML fehlt**
* es war eine (Anfänger-) Hürde für mich, dass nicht explizit darauf hingewiesen worden ist, dass die Schachtelung in YAML- Dateien streng eingehalten werden muss. Zur Definition darf nicht:

```
EG:
   BAD:
        Licht:
            Decke:
                schalten:
                    foo1: 10
                    foo2: 11
EG:
   BAD:
        Licht:
            Wand:
                schalten:
                    foo1: 10
                    foo2: 11
```

eingetragen werden, sondern muss wie folgt aussehen:

```
EG:
   BAD:
        Licht:
            Decke:
                schalten:
                    foo1: 10
                    foo2: 11
            Wand:
                schalten:
                    foo1: 10
                    foo2: 11
```

auch das an Anfang keine Kommentare mit /** bla bla bla */ oder mit #-anfangen
Danke und Gruß, Johannes

  -> **msinn**: In einer späteren Version der Doku werden wir vielleicht eine Einführung in das YAML Format aufnehmen. Das hatten wir weggelassen, da das Standardformat an anderen Stellen Beschrieben ist (Wikipedia, etc.). Den Hinweis bzgl. der Kommentare verstehe ich nicht. Kommentare fangen mit **#** an. (17.12.17)


**fehlende "Seite vor" / "Seite zurück"**
* am Ende des Kapitels: knxd installieren fehlen die weiterleitenden Pfeile. Danke und Gruß, Johannes

  -> **msinn**: Die "Seite vor" / "Seite zurück" Pfeile werden von der Software Sphinx automatisch generiert. Mir ist nicht klar, wieso die Software die Pfeile auf der Seite unterschlägt. (17.12.17)


**Scheduler Methoden**
* Anmerkung: Sollte logics. statt logic. heißen.