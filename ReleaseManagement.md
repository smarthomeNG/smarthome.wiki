##Release Management 

Dieser Artikel beschreibt das Release Manegement von sh.py und die Branching-Strategie in git.

![](release_management.png)

###Die Haupt-Zweige(branch) im git 
Die wichtigsten Zweige von sh.py bestehen aus zwei endlos existierenden Zweigen: 

    master
    develop

Der master Zweig sollte allen bekannt sein und enthält die stabile Version von sh.py. Parallel zum master Zweig existiert ein weiterer Zweig genannt develop.

Der master Zweig ist der Haupt-Zweig der immer in der aktuellen Version der Dateien (HEAD) einen stabilen und produnktions fähigen Zustand von sh.py enthält.

Der develop Zweig enthält in der aktuellen Version(HEAD) den letzten Stand der Entwicklung der einerseits die Änderungen für die nächste stabile Version von sh.py enthält, aber auch instabil sein kann und daher nicht in produktiven Umgebungen verwendet werden sollte.  
Wenn die Sourcen im develop Zweig einen stabilen Zustand erreichen wird daraus eine neue stabile Version im master Zweig erzeugt. Die neue Version im master Zweig wird mit einem 'tag' versehen, der die neue Versionsnummer enthält.

Jedes mal wenn Änderungen in den master Zweig aus einem anderen gemergt werden, führt dies zu einer neuen Version.
Diese Änderungen auf dem master Zweig haben eine hohe Qualität die bedenkenlos in die Produktivumgebung übernommen werden können. Daher finden die Änderungen auf den master Zweit in größeren Abständen die etnsprechende Tests voraussetzen.

