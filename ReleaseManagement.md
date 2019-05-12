## Release Management 

Auf dieser Seite werden die notwendigen Schritte zur Erstellung eines neuen Releases von SmartHomeNG beschrieben. Diese Schritte setzen auf dem Git Workflow Git-flow auf.

- [Release einer neuen Version CORE von SmartHomeNG](#Release-einer-neuen-Version-CORE-von-SmartHomeNG)
- [Plugins Release von SmartHomeNG erzeugen](#Plugins-Release-von-SmartHomeNG-erzeugen)

## Git Workflow für das Release Management

Der Workflow zum erstellen eines Releases ist auf der Seite [[Git-workflow(s)-für-SmartHomeNG]] ausführlich beschrieben.

Der Workflow kann sowohl mit dem Kommandozeilen Tool **git**, als auch mit dem graphischen Client **SoureTree** durchgeführt werden. Eventuell ich es auch möglich andere graphische Clients hierfür zu nutzen. Das wurde jedoch nicht getestet.

## Release einer neuen Version CORE von SmartHomeNG

### Vorbereitung:

* Release Notes für die Anwender Dokumentation schreiben (Deutsch)
* evtl. Release Notes für die Entwickler Dokumentation auf Englisch übersetzen
* (Kurz-)form der Release Notes für smarthomeNG.de verfassen (Kopie aus der Anwenderdoku)
* Kurzform für das knx-user-forum verfassen. (mit Link zu den Release Notes auf smarthomeng.de)

### Release Branch erstellen und anpassen:

* Release-Branch für den Core erzeugen (siehe Git Workflow)
* Release-Branch für das Plugin Repository erzeugen (siehe Git Workflow)

Im **Core Repository**: 

* Core: Anpassung der Versionsnummer in /bin/shngversion.py

  Das passt die Versionsnummer für den Core und für die Dokumentation an

* Core: Eventuell zu entfernende Dateien, die nicht mit in das Release kommen sollen sind nun zu entfernen.
* Core: Datum in den Release Notes in der User- und Developer-Dokumentation setzen.
* Core: ...

Im **Plugin Repository**: 

* Plugins: Plugins entfernen, die noch nicht "Production-Ready" sind
* Plugins: ...



### Release Notes

* Die Release Notes auf der Website freischalten


### Release the release branch**es** to master

Liste der Schritte, die notwendig sind um aus einem bestehenden Release Zweig eine neue Version (master) zu Releasen:

Im **Plugin Repository** (bevor der Core released wird!): 

* den Release Branch in den master Branch mergen
  * den Master Branch auschecken
  * den Release Branch mergen

* ein Version Tag setzen


Im **Core Repository**: 

* den Release Branch in den master Branch mergen
  * den Master Branch auschecken
  * den Release Branch mergen

* ein Version Tag für die Release Nummer setzen (in SourceTree)
* Ein github Release draften, dabei einen Link auf die Release Notes in den Kommentar schreiben
* in den github Release-Notes im master Branch Verweise auf die deuchen/englischen Release Notes in der Webdoku schreiben.


#### Im Nachgang:

Im Plugin repository:

* den release Zweig in den develop Zweig mergen
* ein Version Tag für die Release Nummer setzen
* Ein github Release draften, dabei einen Link auf die Release Notes in den Kommentar schreiben


Im Core repository:

* den release Zweig zurück in den develop Zweig mergen

## Plugins Release von SmartHomeNG erzeugen


#### Neue Version der Dokumentation bauen

* Das Skript `build_doc.sh` aus /doc aus dem master Branch in ein leeres Verzeichnis kopieren
* Das Skript `build_doc.sh` mit der Option -m (Doku aus dem Master Branch bauen) starten
* Die Anwender Doku und die Entwickler Doku auf den Webserver kopieren
* Die vorbereiteten kurzen Release Notes im Forum veröffentlichen


Nach einer Karenzzeit:
* im smartome repository den release Zweig löschen
* im plugin repository den release Zweig löschen

