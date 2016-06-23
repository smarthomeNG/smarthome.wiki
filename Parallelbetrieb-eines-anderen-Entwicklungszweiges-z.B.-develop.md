Zuerst ein neues Verzeichnis erstellen
`sudo mkdir /usr/local/smarthome_test_version`

Anschliessend wird SmartHomeNG in Dieses geklont
```
sudo git clone --progress https://username:password@github.com/smarthomeNG/smarthome /usr/local/smarthome_test_version`
`Nach »/usr/local/smarthome_test_version« wird geklont`
`remote: Counting objects: 11714, done.`
`remote: Compressing objects: 100% (193/193), done.`
`remote: Total 11714 (delta 120), reused 0 (delta 0), pack-reused 11521`
`Objekte werden empfangen: 100% (11714/11714), 8.39 MiB | 2.72 MiB/s, done.`
`Unterschiede werden aufgelöst: 100% (6408/6408), done.`
`Verbundenheit wird überprüft … Fertig.`
```
Den Benutzer smarthome noch zum Eigentümer des Ordners machen
`sudo chown -R smarthome:smarthome /usr/local/smarthome_test_version`

Nun in das neue Verzeichnis wechseln und den Develop-Zweig pullen
`cd /usr/local/smarthome_test_version`
`git pull --progress --no-rebase -v "origin" develop`
`Von https://github.com/smarthomeNG/smarthome`
 `* branch            develop    -> FETCH_HEAD`
 `= [aktuell]         develop    -> origin/develop`
`Automatisches Zusammenfügen von plugins/sqlite_visu2_8/__init__.py`
`Merge made by the 'recursive' strategy.`
 `.gitignore                                         |    8 +`
`...`
 `tox.ini                                            |   29 +`
 `270 files changed, 64144 insertions(+), 410 deletions(-)`
 `create mode 100644 dev/license_header.txt`
`...`
 `create mode 100644 tox.ini`
 
`cd /usr/local/smarthome_test_version/etc`
`touch logic.conf`

Jetzt noch eure Konfi-Dateien aus dem master in die develop kopieren
`cp /usr/local/smarthome/etc/*.* /usr/local/smarthome_test_version/etc`
`cp /usr/local/smarthome/items/*.* /usr/local/smarthome_test_version/items`
`cp /usr/local/smarthome/logics/*.* /usr/local/smarthome_test_version/logics`

Jetzt mal den laufenden SmartHome-Prozess stoppen...
`/usr/local/smarthome/bin/smarthome.py -s`
alternativ
`ps ax | grep smart`
 `1749 ?        Sl     4:47 python3 /usr/local/smarthome/bin/smarthome.py -q`
`30896 ?        Ss     0:00 sshd: smarthome [priv]`
`30995 ?        S      0:00 sshd: smarthome@pts/0`
`31010 ?        Ss     0:00 sshd: smarthome [priv]`
`31059 ?        S      0:00 sshd: smarthome@notty`
`kill -9 1749`

Anschliessend könnt ihr versuchen die neue Instanz zu starten
`/usr/local/smarthome_test_version/bin/smarthome.py`

Falls es nicht klappt checkt mal ob alle [Vorbedingungen](https://github.com/smarthomeNG/smarthome/wiki/Komplettanleitung#smarthomeng-installieren) erfüllt sind.
bei mir musste ich z.B. yaml nachinstallieren
`sudo pip install pyyaml`

