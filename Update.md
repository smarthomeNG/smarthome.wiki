# Update von einer älteren Version

Wenn man Smarthome noch mit git aus dem alten Repository installiert hat (z.B. wie in einer der Komplettanleitungen beschrieben), verweisen die Pfade noch dorthin. Man kann aber recht einfach auf das neue Repository von SmartHomeNG umstellen. Dazu zunächst ins Unterverzeichnis vom smarthome wechseln (kann auf Raspi auch anders sein, z.B. /usr/smarthome) auf den Stand prüfen:

```
cd /usr/local/smarthome
git remote -v
```
Als Anzeige erscheint im Falle des alten Repositories:

```
origin  https://github.com/mknx/smarthome (fetch)
origin  https://github.com/mknx/smarthome (push)
```

Jetzt werden die URL neu gesetzt:

```
git remote set-url origin --add https://github.com/smarthomeNG/smarthome
git remote set-url --delete origin  https://github.com/mknx/smarthome
git remote -v
```

Als Rückmeldung bekommt man nun:

```
origin  https://github.com/smarthomeNG/smarthome (fetch)
origin  https://github.com/smarthomeNG/smarthome (push)
```
Jetzt kann man mit `git pull` den neue Stand herunterladen. Das Ergebnis sieht in etwa so aus:

```
remote: Counting objects: 12, done.
remote: Compressing objects: 100% (10/10), done.
remote: Total 12 (delta 2), reused 1 (delta 1), pack-reused 0
Unpacking objects: 100% (12/12), done.
From https://github.com/smarthomeNG/smarthome
   57c1163..8534021  develop    -> origin/develop
Updating 57c1163..8534021
```
