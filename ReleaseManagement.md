## Release Management 

Auf dieser Seite werden die notwendigen Schritte zur Erstellung eines neuen Releases von SmartHomeNG beschrieben. Diese Schritte setzen auf dem Git Workflow Git-flow auf. 

Bei einem Release sind die folgenden Schritte durchzuführen. Es sind grundsätzlich 3 Releasetypen möglich (Komplett Release, CORE Release und Plugins Release). Abhängig davon ist einer der beiden ersten Schritte (oder beide) auszuführen, gefolgt von den 3 weiteren Schritten.

Die Vergabeweise für Versionsnummern ist unter [[Versionsnummern]] beschrieben.

- [Release Dokumentation vorbereiten](#Release-Dokumentation-vorbereiten)
- [Plugins Release von SmartHomeNG erzeugen](#Plugins-Release-von-SmartHomeNG-erzeugen)
- [CORE Release von SmartHomeNG erzeugen](#CORE-Release-von-SmartHomeNG-erzeugen)
- [Neue Version der Dokumentation bauen](#Neue-Version-der-Dokumentation-bauen)

- [Release Kommunikation](#Release-Kommunikation)
- [Nacharbeiten](#Nacharbeiten)


## Git Workflow für das Release Management

Ein Workflow zum erstellen eines Releases ist auf der Seite [[Git-workflow(s)-für-SmartHomeNG]] ausführlich beschrieben. Dieser Workflow wurde bis zum **Release 1.6.1** genutzt.

Der Workflow kann sowohl mit dem Kommandozeilen Tool **git**, als auch mit dem graphischen Client **SoureTree** durchgeführt werden. Eventuell ich es auch möglich andere graphische Clients hierfür zu nutzen. Das wurde jedoch nicht getestet.

Mit **Release 1.7** kam ein vereinfachter Workflow zum Einsatz, der imp folgenden beschrieben ist. Dieser Workflow verzichtet auf einen extra anzulegenden Release Branch.


## Release Dokumentation vorbereiten

* Release Notes für die Anwender Dokumentation schreiben/komplettieren (Text: Deutsch, Listen: Englisch)
* Bemerkungs-Bock "Arbeitsstand" entfernen
* Release Datum in den Release Notes (User- und Developer-Doku) setzen
* Release Notes für die Developer Dokumentation (Verweis auf Anwender Doku) erstellen und mit Datum versehen
* Release Notes für das Blog (Verweis auf Anwender Doku) erstellen und mit Datum versehen
  - Vorletzte Release Notes: "Wichtig" entfernen


## Plugins Release von SmartHomeNG erzeugen

* Plugins repository (develop): In \_\_init__.py Version auf die Release-Version & branch auf 'master' setzen:
  ```
    def plugin_release():
        return '1.7'

    def plugin_branch():
        return 'master'
  ```
* master branch auschecken
* develop branch mergen & committen 
* eventuell:
  * Plugins entfernen, die noch nicht "Production-Ready" sind und nicht mit in das Release kommen sollen
  * committen
* pushen
* develop branch auschecken
* Plugins repository (develop): In \_\_init__.py Version auf 'nach Release' Version & branch auf 'develop' setzen:
  ```
    def plugin_release():
        return '1.7a'

    def plugin_branch():
        return 'develop'
  ```
* committen & pushen


Damit ist das Plugin Release erfolgt und anschließend kann im develop Branch der Plugins bereits weiterentwickelt werden!


## CORE Release von SmartHomeNG erzeugen

### _Release Branch erstellen und anpassen:_

_alt
- Core: Version in bin/shngversion.py setzen

* Release-Branch für den Core erzeugen, z.B. release-1.6 (siehe Git Workflow)
* Im Release-Branch: 
  * Anpassung der Versionsnummer und Branch Angabe in **/bin/shngversion.py** auf **1.6** und **master**
  * Eventuell zu entfernende Dateien, die nicht mit in das Release kommen sollen sind nun zu entfernen.
  * Datum in den Release Notes in der User- und Developer-Dokumentation setzen.
* Im develop Branch:
  * Anpassung der Versionsnummer in **/bin/shngversion.py** auf **1.6a** -> signalisiert einen Stand nach dem Release
  * Datum in den Release Notes in der User- und Developer-Dokumentation setzen._

- Core: Version in bin/shngversion.py auf "nach Release" setzen

Anschließend kann im develop Branch bereits weiterentwickelt werden!
alt_

### Release-Branch in den master Branch mergen

Liste der Schritte, die notwendig sind um aus einem bestehenden Release Zweig eine neue Version (master) zu Releasen:

* den Release Branch in den master Branch mergen
  * den Master Branch auschecken
  * den Release Branch mergen
  * Eventuell vorhandene Konflikte auflösen
  * Commit und Push nicht vergessen!
  * Auf gitgub ein Release anlegen, dabei einen Link auf die Release Notes in den Kommentar schreiben und einen Version Tag (z.B.: v1.6) setzen


## Neue Version der Dokumentation bauen

Bei einem reinen Plugin Release ist es auch sinnvoll die Dokumentation neu zu bauen und zu veröffentlichen. Dabei wird zwar keine der Änderungen an den Dokuemntationsseiten aus dem Core übernommen, es werden jedoch Veränderungen an den Plugin Dokumentationen (und neue Plugins) in die Dokumentation aufgenommen,´.

* Das Skript `build_doc.sh` aus /doc aus dem master Branch in ein leeres Verzeichnis kopieren
* Das Skript `build_doc.sh` mit der Option -m (Doku aus dem Master Branch bauen) starten
* Die Anwender Doku (das Verzeichnis **html**) aus work/user/build auf den Webserver kopieren und in **user** umbenennen
* bei Bedarf: Die Entwickler Doku (das Verzeichnis **html**) aus work/developer/build auf den Webserver kopieren und in **developer** umbenennen


## Release Kommunikation

* Blog Artikel veröffentlichen/freischalten
* Kurzen Artikel für das Forum mit Hinweisen zum Update Prozess und Verweis auf die Release Notes erstellen
  * Artikel im Forum veröffentlichen (und "pinnen")
* Release Info auf gitter posten


## Nacharbeiten

Nach einer Karenzzeit:
* im smartome repository den release Zweig löschen
* im plugin repository den release Zweig löschen