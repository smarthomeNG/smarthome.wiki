## Release Management 

Auf dieser Seite werden die notwendigen Schritte zur Erstellung eines neuen Releases von SmartHomeNG beschrieben. Doese Schritte setzen auf dem Git Workflow Git-flow auf.

## Git Workflow für das Release Management

Der Workflow zum erstellen eines Releases ist auf der Seite [[Git-workflow(s)-für-SmartHomeNG]] ausführlich beschrieben.

Der Workflow kann sowohl mit dem Kommandozeilen Tool **git**, als auch mit dem graphischen Client **SoureTree** durchgeführt werden. Eventuell ich es auch möglich andere graphische Clients hierfür zu nutzen. Das wurde jedoch nicht getestet.

## Release einer neuen Version von SmartHomeNG:

**Vorbereitung**:

* Release Notes für die Anwender Dokumentation schreiben (Deutsch)
* Release Notes für die Entwickler Dokumentation auf Englisch übersetzen
* Kurzform der Release Notes für das knx-user-forum verfassen.

**Release Branch erstellen und anpassen**:

* Release-Branch für den Core erzeugen (siehe Git Workflow)
* Release-Branch für das Plugin Repository erzeugen (siehe Git Workflow)

Im Core Repository: 

* Core: Anpassung der Versionsnummer in /bin/shngversion.py

  Das passt die Versionsnummer für den Core und für die Dokumentation an

* Core: Eventuell zu entfernende Dateien, die nicht mit in das Release kommen sollen sind nun zu entfernen.
* Core: ...

Im Plugin Repository: 

* Plugins: Plugins entfernen, die noch nicht "Production-Ready" sind
* Plugins: ...



### Release the release branch to master

Liste der Schritte, die notwendig sind um aus einem bestehenden Release Zweig eine neue Version (master) zu Releasen:

Im Core Repository: 

* den Release Branch in den master Branch mergen
* ein Version Tag setzen
* in den Release Notes im master Branch Verweise auf die deuchen/englischen Release Notes in der Webdoku schreiben.

Im Core Repository: 

* den Release Branch in den master Branch mergen
* ein Version Tag setzen




Im Plugin Repository: 
* [Release der Plugins](#release-einer-neuen-version-der-plugins) durchführen

Im smarthome repository:
* den release Zweig in den develop Zweig mergen
* den release Zweig in den master Zweig mergen
* den master Zweig mit der Release Nummer taggen
* im master Zweig das submodule plugin auf den aktuellen commit des master-Zweiges im plugin repository setzen

Neue Version der Dokumentation bauen
* master branch auschecken
* Requirements in ../doc/requirements.txt beachten
* cd ../doc
* make clean
* make html

Nach einer Karenzzeit:
* im smartome repository den release Zweig löschen


### Release einer neuen Version der Plugins

Liste der Schritte, die notwendig sind um einen neuen **master** Zweig des plugin-Repositories zu erzeugen (Plugin-Release):

#### to be continued...


### Release einer neuen Version **eines** Plugins

Liste der Schritte, die notwendig sind um ein Plugin in den **master** Zweig des plugin-Repositories zu überführen (Einzel-Release):

#### to be continued...