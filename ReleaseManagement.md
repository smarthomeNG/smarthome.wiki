## Release Management 

## Git Workflow für das Release Management

Der Workflow zum erstellen eines Releases ist auf der Seite [[Git-workflow(s)-für-SmartHomeNG]] ausführlich beschrieben.


### Release einer neuen Version

Liste der Schritte, die notwendig sind um aus einem bestehenden Release Zweig eine neue Version (master) zu Releasen:

Im plugin repository: 
* den develop Zweig in den master Zweig mergen

Im smarthome repository:
* den release Zweig in den develop Zweig mergen
* den release Zweig in den master Zweig mergen
* den master Zweig mit der Release Nummer taggen
* im master Zweig das submodule plugin auf den aktuellen commit des master-Zweiges im plugin repository setzen

Nach einer Karenzzeit:
* im smartome repository den release Zweig löschen