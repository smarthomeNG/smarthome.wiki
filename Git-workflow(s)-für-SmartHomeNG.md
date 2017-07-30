Diese Seite beschreibt den für SmartHomeNG verwendeten Workflow für

* die "normale" Entwicklung
* die Entwicklung größerer Features (mit Branching)
* die Erstellung von Releases
* die Erstellung von Hotfixes

Der hier verwendete **Gitflow** Workflow ist abgeleitet von [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) (Autor: Vincent Driessen)

Weitere Informationen zu **Gitflow** finden sich auch [hier](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow) in den [Git Tutorials](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow) bei Atlassian.

Der graphische Git Client SoureTree von Atlassian unterstützt **Gitflow**. Ein [Blog hierzu](https://blog.sourcetreeapp.com/2012/08/01/smart-branching-with-sourcetree-and-git-flow/) findet sich auch bei Atlassian.

## Gitflow Überblick

<img width="70%" alt="git-flow" src="http://nvie.com/img/git-model@2x.png">

## Die Haupt-Zweige/Branches

Im Kern ist das Entwicklungsmodell sehr stark von vorhandenen Modellen. Der zentrale Repo hält zwei Branches (Zweige) mit einer unendlichen Lebensdauer:

* master
* develop

Der **master** Branch (origin/master) sollte jedem Git-Benutzer vertraut sein. Parallel zum **master** Branch existiert ein weiterer Branch namens **develop**.

Wir betrachten **origin/master** als Hauptzweig, wo der Quellcode von HEAD immer einen **produktionsbereiten Zustand** reflektiert.

Wir betrachten den **origin/develop** den Hauptzweig, wo der Quellcode von HEAD immer einen Zustand mit den **zuletzt gelieferten Entwicklungsänderungen** für die nächste Version widerspiegelt. Manche nennen dies die "Integration-Branch".

Wenn der Quellcode im **develop** Branch einen stabilen Punkt erreicht und bereit ist, freigegeben zu werden, sollten alle Änderungen wieder in den Master verschmolzen und dann mit einer Freigabenummer versehen werden. Wie dies im Detail geschehen wird, wird unten erörtert.

Deshalb ist jedes Mal wenn Änderungen wieder in den **master** gemerged werden, per Definition ein neues Produktions-Release.

### to be continued...