### Für die auf https://www.smarthomeNG.de/user veröffentlichte Anwender Dokumentation, bitte hier Kommentare Wünsche und gefundene Fehler zur Anwender Dokumentation eintragen (auf dieser Seite):

_**Plugins**_
* Könnte man eventuell für die Plugins welche im Wiki von GitHub unter "Plugins außerhalb des SmartHomeNG Repository" 
geführt sind (bspw. "Autoblind") einen Link auf die jeweilige Seite hinterlegen oder (noch besser) die jeweiligen Beschreibungen (falls vorhanden) komplett in die neue Doku übernehmen? Danke und schönen Gruß, Boomer55

  -> **msinn**: Hinweis in der Doku ergänzt, dass diese Seiten automatisch generiert werden. Link auf entsprechende Wiki Seite aufgenommen. (17.12.17)

_**Plugins/System Plugins**_
* Deutsch und Englisch gemischt - Dürfte vermutlich ja eh bekannt sein ;-) Danke und Gruß, Boomer55

  -> **msinn**: Hinweis in der Doku ergänzt, dass diese Seiten automatisch generiert werden. Sprachmischung kann nur durch Plugin Autoren aufgelöst werden. (17.12.17)

_**Konfiguration/Konfigurationsdateien**_
* Aus meiner Sicht würde generell die Beschreibung des neuen YAML-Formates vollkommen reichen. Die zusätzliche Beschreibung des alten CONF-Formates macht das Ganze eher unübersichtlich - Meine Meinung ;-) Danke und Gruß, Boomer55

  -> **msinn**: Da noch eine größere Anzahl Anwender nicht auf yaml umgestellt hat, sind noch beide Formate beschrieben. Das wird sich ändern, wenn wir das alte Konfigurationsformat retiren. Dann werden auch die .CONF Beispiele aus der Doku entfernt. (17.12.17)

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

_**Konfiguration/Module/Plugins**_
* Der Unterschied zwischen der Beschreibung unter dem anfangs angeführten Menüpunkt und der Beschreibung unter "Konfiguration/Konfigurationsdateien/plugin.yaml" erschließt sich mir als "DAU-Vertreter" leider nicht ;-) Eventuell beides zusammenlegen? Danke und Gruß, Boomer55

  -> **msinn**: Nein, nicht zusammenlegen. Module sind eine Erweiterung des Cores, die den Plugins zur Verfügung stehen. Bilden also eine erweiterte API für Plugin Entwickler. Erklärung auf den Modulseiten umformuliert, so dass die Funktion hoffentlich klarer wird. (17.12.17)

_**Konfiguration/Module/Logiken**_
* Eventuell könnten auch hier die unter anfangs angeführtem Menüpunkt und die Beschreibung unter Konfiguration/Konfigurationsdateien/logic.yaml" zusammengeführt werden? Möglicher Denk- oder Verständnisfehler meinerseits natürlich nicht ausgeschlossen ;-)  Danke und Gruß, Boomer55
 
  -> **msinn**: Unter **Konfiguration/Konfigurationsdateien** wird ein Überblick beschrieben, welche Dateien es gibt und wie sie grob aufgebaut sind. Unter **Konfigurationdateien/<Items/Module/Plugins/Logiken/Logging/Szenen>** wird dagegen ausführlicher beschrieben, wie die entsprechenden Teile von SmartHomeNG zu konfigurieren sind. (17.12.17)

* Scheduler Methoden, Anmerkung: Sollte logics. statt logic. heißen.

**fehlende "Seite vor" / "Seite zurück"**
* am Ende des Kapitels: knxd installieren fehlen die weiterleitenden Pfeile. Danke und Gruß, Johannes

  -> **msinn**: Die "Seite vor" / "Seite zurück" Pfeile werden von der Software Sphinx automatisch generiert. Mir ist nicht klar, wieso die Software die Pfeile auf der Seite unterschlägt. (17.12.17)
