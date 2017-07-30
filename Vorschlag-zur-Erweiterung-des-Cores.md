
## Ausgangslage

Bisher wurde bei Features die in den Core implementiert werden sollten diskutiert, dass der Core schlank bleiben sollte. Features sind deshalb im allgemeinen rein als Plugins implementiert worden.

Das führt jedoch zu Problemen, wenn diese Features aus anderen Plugins genutzt werden sollen.

* Es muss sichergestelt sein, dass das Plugin mit dem Feature vor den nutzenden Plugins geladen/initialisiert wird
* Wenn nutzende Plugins dazu die Konfiguration des implementierenden Plugins ändern müssen (Blockly/Backend) wird es endgültig unübersichtlich bzw. kaum handlebar

Es ist deshalb sinnvoll weitere Features in den Core zu implementieren. Allerdings sollte die _Schlankheit_ des Cores dabei erhalten bleiben.

## Vorschlag

Weitere Features sollten in Form von Modulen implementiert werden, die aus eigenen Dateien bestehen (analog zu Plugins). Diese Module können je nach Konfiguration der Installation geladen werden (oder auch nicht).

Alle konfigurierten Module werden geladen und initialisiert, bevor die Plugins geladen werden. Damit stehen die implementierten Klassen oder Funktionen den Plugins zur Verfügung.

Die Module werden in einem Verzeichnis **modules** abgelegt und mit einem Loader ähnlich zum Plugin-Loader geladen.

Die Konfiguration der Module erfolgt durch eine Datei **etc/module.yaml**, die einen zu **etc/plugin.yaml** kompatiblen Syntax hat:

```yaml
modul1:
    class_name: testmodul
    class_path: modules.testmodul
    param1: x
    param2: y
    param3: z
```

> Module können Parameter haben, müssen aber nicht.

## Ideen für Module

Folgende Module schweben mir initial vor:

### backend html

Grundkonfiguration von CherryPy. Damit wird es möglich, mehreren voneinander unabhängigen Plugins eine Browserschnittstelle für SmartHomeNG zur Verfügung zu stellen. 
So kann ein Blockly Logik Editor als unabhängiges Plugin implentiert werden und muss nicht mit dem Backend Plugin verwoben sein.

### Database

Die Diskussion das Datenbank Layer in den Core zu ziehen ist nicht neu. Damit könnten Plugins Datenbanken für beliebige Zwecke nutzen.

Das bisherige database Plugin zum Aufzeichnen von Timelines würde erhalten bleiben, es würde allerdings das database Modul nutzen, um die Datenbank Kernfunktionen auszuführen.

### mqtt Protokoll (und evtl. auch andere Protokolle)

Wenn das mqtt Protokoll im Core implementiert ist, würde das bisherige mqtt Plugin nur noch ein Interface sein, um direkt auf mqtt Messages zuzugreifen.

Andere Plugins, die ein logisches Protokoll zur Steuerung von Devices auf dem mqtt Protokoll aufsetzen, könnten sehr einfach die mqtt Implementierung nutzen und müssten nur ihr eigenes logisches Protokoll implementieren.

## Kommentar 1

Ich bin auf jeden Fall dafür das CherryPy für 1.4 in den Core verlagert wird um damit weiteren Plugins die Möglichkeiten der Webschnittstelle zu geben. 
Allerdings bin ich auch der Meinung, das Backend als festen Bestandteil des Cores zu machen. Es ist für Anfänger einfacher wenn man etwas hat wo man schauen kann, was denn nun wirklich von einer Konfiguration angekommen ist.
Dazu sollten einige Funktionen des Backends erweitert werden.
BMX

> Das backend kann man in einem späteren Schritt sicher auch von einem Plugin zu einem Modul machen. Das sehe ich im Moment allerdings nicht als Priorität. Wir haben auch noch andere Plugins, die näher am Core sind, da sie nicht nur das Standard Plugin-Interface nutzen (z.B. CLI). Wir müssen uns bei der Weiterentwicklung nur bewusst sein, dass diese Core-nahen Plugins eine höhere Abhängigkeit zur Core Version haben als die anderen Plugins.
msinn

## Kommentar 2

Wie bildest Du Abhängigkeiten zwischen Modulen ab? MQTT würde ich bspw. nicht nutzen wollen. Was ist, wenn andere dann aber darauf aufbauen?
CherryPy als Pflicht könnte ggf auf schmalen Systemen wie dem Raspi1 problematisch sein. Ich frage mich aber auch, ob wir mit den Hardwareanforderungen nicht zumindest eine Stufe höher gehen wollen. Einen Raspi 3 sollte sich jeder leisten können. Wir sollten diese aber auch mal irgendwo grundlegend definieren. Gerade mit dem Database Plugin könnte eine 16gb SD Karte bspw. schnell eng werden.
Ansonsten ansich eine gute Idee, ich habe nur Sorge, dass Einsteiger irgendwann schon am Konfigurieren scheitern. Wir brauchen mit einer solchen Sache dringend auch eine Möglichkeit neben dem direkten Editieren von Textfiles das Ganze komfortabler zu machen. Ich würde zudem noch nicht zu viele Modules vorsehen, da die 1.4 dann wieder wegen Aufwand unsererseits Ewigkeiten braucht. Wenn wir das machen sollte bspw. Blockly bis 1.5 warten und nur die Einbindung von Modules + die grafische Konfiguration Vorrang haben.
psilo909

> Um Module optional zu machen, damit Du MQTT nicht nutzen musst oder CherryPy auf schmalen Systemen nicht zu Problemen führt, ist meine Idee daraus einzelne Module zu machen und die Features nicht fest in den Core zu integrieren. Ob Du ein Modul verwenden möchtest, entscheidest Du in der Datei Datei **etc/module.yaml**, wo Du analog zur **etc/plugin.yaml** Module konfigurieren oder auskommentieren kannst.
>
> Ich würde initial auch nur CherryPy als Modul für die v.14 implementieren wollen. Die anderen Module hatte ich nur aufgeführt um die Idee der Module zu verdeutlichen.
>
> Die Sorge mit der Komplexität der Konfiguration habe ich auch. Deshalb möchte ich in Richtung einer Konfiguration über das Backend Plugin. Allerdings würde im aktuellen Zustand des Backends das Plugin für uns zu komplex zum maintainen. Deshalb möchte ich die Möglichkeit schaffen die html Oberfläche auf verschiedene Plugins aufzuteilen (im ersten Schritt Blockly ausgliedern). Blockly sehe ich im Moment auch eher in v1.5, schon weil dazu erstmal die Pflege der Logiken (incl. Config) erstmal aus shNG heraus möglich sein muss.
msinn

> Btw.: MQTT kann eine gute Möglichkeit sein eine Kopplung zwischen zwei shNG Systemen zu bewerkstelligen.
msinn
