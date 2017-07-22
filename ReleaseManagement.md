## Release Management 

For english version see: [git workflows](https://www.atlassian.com/git/tutorials/comparing-workflows/)

Dieser Artikel beschreibt das Release Management von SmartHomeNG und die Branching-Strategie in git.



[[assets/release_management.png]]


### Die Haupt-Zweige(branch) im git 

Die wichtigsten Zweige von SmartHomeNG bestehen aus zwei endlos existierenden Zweigen: 
* master
* develop

Der master Zweig sollte allen bekannt sein und enthält die stabile Version von SmartHomeNG. Parallel zum master Zweig existiert ein weiterer Zweig genannt develop.

Der master Zweig ist der Haupt-Zweig der immer in der aktuellen Version der Dateien (HEAD) einen stabilen und produktions fähigen Zustand von SmartHomeNG enthält.

Der develop Zweig enthält in der aktuellen Version(HEAD) den letzten Stand der Entwicklung der einerseits die Änderungen für die nächste stabile Version von SmartHomeNG  enthält, aber auch instabil sein kann und daher nicht in produktiven Umgebungen verwendet werden sollte.  
Wenn die Sourcen im develop Zweig einen stabilen Zustand erreichen wird daraus eine neue stabile Version im master Zweig erzeugt. Die neue Version im master Zweig wird mit einem 'tag' versehen, der die neue Versionsnummer enthält.

Jedes mal wenn Änderungen in den master Zweig aus einem anderen gemergt werden, führt dies zu einer neuen Version.
Diese Änderungen auf dem master Zweig haben eine hohe Qualität die bedenkenlos in die Produktivumgebung übernommen werden können. Daher finden die Änderungen auf den master Zweig in größeren Abständen, die entsprechende Tests voraussetzen statt.

### Unterstützende Zweige 

Zusätzlich zu den Haupt-Zweigen master und develop werden mehrere unterstützende Zweige mit beschränkter Lebensdauer verwendet.
Diese Zweige sind notwendig um eine Parallelentwicklung, die Erzeugung stabiler Versionen und bugfixes zu ermöglichen.
Sie können nur zur bestimmten Zeiten existieren und auch ganz gelöscht werden. 

Diese Zweige bestehen aus:
*    Feature Zweige
*    Release Zweige
*    Hotfix Zweige

Jeder dieser Zweige hat, auch wenn sie technisch identisch sind, einen bestimmtem Verwendungszweck und seine eigenen Regeln.
Auch werden diese Zweige nur aus den master und develop Zweigen erzeugt und auch wieder zurück in 
diese überführt.    



#### Feature-Zweige

* Werden erzeugt aus dem Zweig: **develop**
* Müssen wieder in den Zweig gemergt werden: **develop**
* Namenskonvention: **alles außer master, develop, release-*, oder hotfix-***

Feature-Zweige werden für die Entwicklung von Features für eines der nächsten Releases verwendet und müssen nicht zwingend in das origin Repository geschoben werden.

Erstellt werden kann ein Feature-Zweig wie folgt:

`$ git checkout -b new_feature develop` 

Um so den Feature-Zweig wieder mit dem develop-Zweig zusammen zu führen wird wie folgt verfahren. Dabei wird der Feature-Zweig wieder gelöscht: 
```
$ git checkout develop

$ git merge --no-ff new_feature

$ git branch -d new_feature

$ git push origin develop
```

#### Release-Zweige

* Werden erzeugt aus dem Zweig: **develop**
* Werden wieder in den Zweig gemergt werden: **develop und master**
* Namenskonvention: **release-***

#### Hotfix Zweige

* Werden erzeugt aus dem Zweig: **master**
* Müssen wieder in den Zweig gemergt werden: **master und develop**
* Namenskonvention: **hotfix-**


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
