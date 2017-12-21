# **Diese Wiki Seite ist veraltet** 

### Diese Seite wird nicht mehr weiter gepflegt

Die Dokumentation unter www.smarthomeNG.de enthält eine Liste mit den gleichen Informationen, die beim
bau der Dokumentation automatisch aus den Metadaten der Plugins erzeugt wird. Dadurch wird die Liste bei 
jedem Bau der Dokumentation automatisch aktualisiert.

Die Anwender Dokumentation unter https://www.smarthomeNG.de/user enthält eine Plugin Übersicht in deutscher Sprache, während die Entwickler Dokumentation unter https://www.smarthomeNG.de/developer die selbe Übersicht in englischer Sprache enthält.
#### &nbsp;


## Einleitung

Ein Tag- oder Nachtobjekt kann zur Ansteuerung von Status-LEDs, Präsenzmeldern oder ähnlichem genutzt werden.

**Tag-Item:**
Ist "true" (also 1) von Sonnenaufgang bis Sonnenuntergang, danach ist es "false" (also 0)

**Nacht-Item:**
Ist "true" (also 1) von Sonnenuntergang bis Sonnenaufgang, danach ist es "false" (also 0)

Welches der beiden Items man nutzen will, bleibt jedem selbst überlassen. Schließlich ist der Status des jeweiligen Items bereits eindeutig. Wichtig dafür ist natürlich, dass die richtigen Geo-Koordinaten und die Zeitzone in der smarthome.conf ([Beschreibung siehe Link](https://github.com/smarthomeNG/smarthome/wiki/Configuration)) hinterlegt sind sowie die aktuelle Uhrzeit auf dem Rechner eingestellt ist. 
Um Tag/Nacht-Items zu erstellen, bringt SmarthomeNG bereits alles mit. Man kann einfach auf die SmarthomeNG internen Items `env.location.day` und `env.location.night` zugreifen.

## Beispiele: 
### Nutzung mit neuen items:
<pre>
[tag]
    type = num
    knx_dpt = 1
    knx_send = 0/0/103
    knx_reply = 0/0/103
    eval = sh.env.location.day()
    eval_trigger = env.location.day

[nacht]
    type = num
    knx_dpt = 1
    knx_send = 0/0/104
    knx_reply = 0/0/104
    eval = sh.env.location.night()
    eval_trigger = env.location.night
</pre>

### Nutzung der SmarthomeNG internen items:
<pre>
[env]
    [[location]]
        [[[day]]]
            name  = Tag
            knx_dpt = 1
            knx_send = 0/0/103
            knx_reply = 0/0/103

[env]
    [[location]]
        [[[night]]]
            name  = Nacht
            knx_dpt = 1
            knx_send = 0/0/104
            knx_reply = 0/0/104
</pre>

