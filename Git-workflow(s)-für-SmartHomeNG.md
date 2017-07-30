Diese Seite beschreibt den für SmartHomeNG verwendeten Workflow für

* die "normale" Entwicklung
* die Entwicklung größerer Features (mit Branching)
* die Erstellung von Releases
* die Erstellung von Hotfixes

Der hier verwendete **Gitflow** Workflow ist abgeleitet von [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) (Autor: Vincent Driessen)

Weitere Informationen zu **Gitflow** finden sich auch [hier](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow) in den [Git Tutorials](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow) bei Atlassian.

Der graphische Git Client SoureTree von Atlassian unterstützt **Gitflow**. Ein [Blog hierzu](https://blog.sourcetreeapp.com/2012/08/01/smart-branching-with-sourcetree-and-git-flow/) findet sich auch bei Atlassian.

## Gitflow Überblick

<img width="70%" alt="git-flow" src="https://github.com/smarthomeNG/smarthome/wiki/assets/gitflow_git-model@2x.png">

## Die Haupt-Zweige/Branches

Im Kern ist das Entwicklungsmodell sehr stark von vorhandenen Modellen. Der zentrale Repo hält zwei Branches (Zweige) mit einer unendlichen Lebensdauer:

* master
* develop

Der **master** Branch (origin/master) sollte jedem Git-Benutzer vertraut sein. Parallel zum **master** Branch existiert ein weiterer Branch namens **develop**.

Wir betrachten **origin/master** als Hauptzweig, wo der Quellcode von HEAD immer einen **produktionsbereiten Zustand** reflektiert.

Wir betrachten den **origin/develop** den Hauptzweig, wo der Quellcode von HEAD immer einen Zustand mit den **zuletzt gelieferten Entwicklungsänderungen** für die nächste Version widerspiegelt. Manche nennen dies die "Integration-Branch".

Wenn der Quellcode im **develop** Branch einen stabilen Punkt erreicht und bereit ist, freigegeben zu werden, sollten alle Änderungen wieder in den Master verschmolzen und dann mit einer Freigabenummer versehen werden. Wie dies im Detail geschehen wird, wird unten erörtert.

Deshalb ist jedes Mal wenn Änderungen wieder in den **master** gemerged werden, per Definition ein neues Produktions-Release.

## Unterstützende Zweige/Branches

Neben den Hauptzweigen **master** und **develop** nutzt unser Entwicklungsmodell eine Vielzahl von unterstützenden Branches, um die parallele Entwicklung zwischen den Teammitgliedern zu erleichtern, die Verfolgung von Features zu erleichtern, sich auf Produktionsfreigaben vorzubereiten und bei der schnellen Fehlerbehebung zu helfen. Anders als die Hauptzweige haben diese Zweige immer eine begrenzte Lebensdauer, da sie schließlich entfernt werden.

Die verschiedenen Arten von Zweigen, die wir verwenden können, sind:

* Feature Branches
* Release Branches
* Hotfix Branches

Jeder dieser Zweige hat einen bestimmten Zweck und ist an strenge Regeln gebunden, welche Zweige ihre Ursprungszweige sein können und welche Zweige ihre Zusammenführungsziele sein müssen. Wir werden in einer Minute durch sie gehen.

Keineswegs sind diese Zweige "besonders" aus technischer Sicht. Die Zweigarten werden durch die Art und Weise, wie wir sie verwenden, kategorisiert. Sie sind natürlich normale Git-Zweige.

### Feature branches 

<img width="15%" alt="git-flow Feature-Branch" src="https://github.com/smarthomeNG/smarthome/wiki/assets/gitflow_fb@2x.png">

Können abzweigen von:

> **develop**

Müssen wieder gemerged werden in:

> **develop**

Branch Namenskonvention:

> Alles außer **master**, **develop**, **Release-\*** oder **Hotfix-\***

Feature-Branches werden verwendet, um neue Features für die bevorstehende oder eine ferne Zukunft Release zu entwickeln. Wenn man die Entwicklung eines Merkmals beginnt, kann das Release, in die diese Funktion eingebaut wird, noch unbekannt sein. Das Wesen eines Feature Branches ist, dass er existiert, solange das Feature in der Entwicklung ist. Er wird aber schließlich wieder in **develop** gemerged (um das neue Feature der kommenden Veröffentlichung hinzufügen) oder verworfen (im Falle eines enttäuschenden Experiments).

Feature-Zweige existieren häufig nur im Entwickler-Repos, nicht im **origin**. Es kann jedoch sinnvoll sein, Feature Branches auf github zu pushen, damit Andere die Entwicklung testen und/oder kommentieren können.

#### Erstellen eines Feature-Branches

Zum Start der Arbeit an einem neuen Feature, erzeuge einen Branch von **develop**.

> Switch to a new branch "myfeature"
>
> ```
> $ Git checkout -b myfeature develop
> ```

Oder mit **SourceTree**:

* mit dem Befehl **Branch**:

    <img width="50%" alt="git-flow merge Feature-Branch" src="https://github.com/smarthomeNG/smarthome/wiki/assets/gitflow_soutcetree_branch.jpg">

#### Einen fertigen Feature-Branch in **develop** integrieren

Fertige Funktionen können in den **develop** Branch gemerged werden, um sie in die kommende Version zu bringen:

> Switch to branch 'develop'
> ```
> $ git checkout develop
> ```

> merge feature
> ```
> $ git merge --no-ff myfeature
>    Updating ea1b82a..05e9557
>    (Summary of changes)
> ```

> Delete branch myfeature (was 05e9557).
> ```
> $ git branch -d myfeature
> ```

> Push changes to gitgub
> ```
> $ git push origin develop
> ```

Das -no-ff-Flag veranlasst den Merge, immer ein neues Commit-Objekt zu erstellen, auch wenn der Merge mit einem Fast-Forward durchgeführt werden könnte. Dies vermeidet es, Informationen über die historische Existenz eines Feature-Zweigs zu verlieren und gruppiert alle Commits, die zusammen das Feature hinzugefügt haben.

Vergleiche:

<img width="60%" alt="git-flow merge Feature-Branch" src="https://github.com/smarthomeNG/smarthome/wiki/assets/gitflow_merge-without-ff@2x.png">

Im zweiten Fall ist es unmöglich, aus der Git-Geschichte zu sehen, welche der Commit-Objekte zusammen ein Feature implementiert haben - man müsste manuell alle Log-Meldungen lesen. Das Zurücksetzen eines ganzen Merkmals (d.h. eine Gruppe von Commits), ist im zweiten Fall gruselig, während es leicht gemacht wird, wenn das Flag --no-ff verwendet wurde.

Ja, es werden ein paar mehr (leere) Commit-Objekte erstellt, aber der Vorteil überwiegt die Nachteile.

Oder mit **SourceTree**:

* den Featurebranch (**myfeature**) auschecken
* mit dem Befehl **Merge**:

    <img width="70%" alt="git-flow merge Feature-Branch" src="https://github.com/smarthomeNG/smarthome/wiki/assets/gitflow_soutcetree_merge.jpg">

* mit dem Befehl **Branch** den Featurebranch löschen

    <img width="50%" alt="git-flow merge Feature-Branch" src="https://github.com/smarthomeNG/smarthome/wiki/assets/gitflow_soutcetree_branch_delete.jpg">


### to be continued...