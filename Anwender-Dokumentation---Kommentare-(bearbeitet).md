# bearbeitete Kommentare zur Anwender Dokumentation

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

_**Konfiguration/Module/Plugins**_
* Der Unterschied zwischen der Beschreibung unter dem anfangs angeführten Menüpunkt und der Beschreibung unter "Konfiguration/Konfigurationsdateien/plugin.yaml" erschließt sich mir als "DAU-Vertreter" leider nicht ;-) Eventuell beides zusammenlegen? Danke und Gruß, Boomer55

  -> **msinn**: Nein, nicht zusammenlegen. Module sind eine Erweiterung des Cores, die den Plugins zur Verfügung stehen. Bilden also eine erweiterte API für Plugin Entwickler. Erklärung auf den Modulseiten umformuliert, so dass die Funktion hoffentlich klarer wird. (17.12.17)

_**Konfiguration/Module/Logiken**_
* Eventuell könnten auch hier die unter anfangs angeführtem Menüpunkt und die Beschreibung unter Konfiguration/Konfigurationsdateien/logic.yaml" zusammengeführt werden? Möglicher Denk- oder Verständnisfehler meinerseits natürlich nicht ausgeschlossen ;-)  Danke und Gruß, Boomer55
 
  -> **msinn**: Unter **Konfiguration/Konfigurationsdateien** wird ein Überblick beschrieben, welche Dateien es gibt und wie sie grob aufgebaut sind. Unter **Konfigurationdateien/<Items/Module/Plugins/Logiken/Logging/Szenen>** wird dagegen ausführlicher beschrieben, wie die entsprechenden Teile von SmartHomeNG zu konfigurieren sind. (17.12.17)
