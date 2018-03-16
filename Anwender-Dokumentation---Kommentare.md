### Für die auf https://www.smarthomeNG.de/user veröffentlichte Anwender Dokumentation, bitte hier Kommentare Wünsche und gefundene Fehler zur Anwender Dokumentation eintragen (auf dieser Seite):

Bearbeitete Kommentare sind auf der Seite [[Anwender Dokumentation - Kommentare (bearbeitet)]] zu finden.

Ein Update der Doku unter https://www.smarthomeNG.de (welches die Hinweise einschließt) wird voraussichtlich Ende März erfolgen.


## Kommentare

**Hinweis von heckmannju:**

Hi,
kannst du in die Installationsanleitung noch folgendes aufnehmen

sudo gpasswd --add smarthome dialout

oder das bestehende umd die Gruppe dailout erweitern.

sudo usermod -aG www-data,sudo,dailout smarthome Das braucht man damit der user auf tty geräte zugreifen kann. Wird von sehr vielen plugins benötigt die HW wie rs232 oder rs485 benötigen.


---


**Hinweis von heckmannju:**

In der Komplettanleitung fehlt ein Hinweis, dass bei PHP7 ml_string extra installiert werden muss.

  -> **msinn**: Ist in der Anwender-Doku in develop nachgepflegt. (10.03.18)


---


**spezieller Hinweis für YAML fehlt**
* es war eine (Anfänger-) Hürde für mich, dass nicht explizit darauf hingewiesen worden ist, dass die Schachtelung in YAML- Dateien streng eingehalten werden muss. Zur Definition darf nicht:

```
EG:
   BAD:
        Licht:
            Decke:
                schalten:
                    foo1: 10
                    foo2: 11
EG:
   BAD:
        Licht:
            Wand:
                schalten:
                    foo1: 10
                    foo2: 11
```

eingetragen werden, sondern muss wie folgt aussehen:

```
EG:
   BAD:
        Licht:
            Decke:
                schalten:
                    foo1: 10
                    foo2: 11
            Wand:
                schalten:
                    foo1: 10
                    foo2: 11
```

auch das an Anfang keine Kommentare mit /** bla bla bla */ oder mit #-anfangen
Danke und Gruß, Johannes

  -> **msinn**: In einer späteren Version der Doku werden wir vielleicht eine Einführung in das YAML Format aufnehmen. Das hatten wir weggelassen, da das Standardformat an anderen Stellen Beschrieben ist (Wikipedia, etc.). Den Hinweis bzgl. der Kommentare verstehe ich nicht. Kommentare fangen mit **#** an. (17.12.17)

  -> **msinn**: Ein Kurzüberblick über YAML ist in die Anwender-Doku develop nachgepflegt. (10.03.18)

**fehlende "Seite vor" / "Seite zurück"**
* am Ende des Kapitels: knxd installieren fehlen die weiterleitenden Pfeile. Danke und Gruß, Johannes

  -> **msinn**: Die "Seite vor" / "Seite zurück" Pfeile werden von der Software Sphinx automatisch generiert. Mir ist nicht klar, wieso die Software die Pfeile auf der Seite unterschlägt. (17.12.17)


---


**on_update / on_change**
http://smarthomeng.de/user/konfiguration/items_standard_attribute_on_update.html?highlight=on_update
Im Beispiel von on_update steht:
```# nur wenn sich der Wert von itemA ändert ```
Müsste es nicht on_change davor heißen?

Was passiert eigentlich, wenn das Item mit enforce_updates belegt ist. Wird dann on_change auch immer ausgeführt? 
Weiters wäre super, wenn noch ein Beispiel für das eval bzw. prev_value Platz fände. 
Falls ich es richtig verstanden habe z.B.:
```
itemA:
   on_change: itemB = value                 # nur bei einer Änderung von itemA. value entspricht aktuellem Wert des Items 

itemA:
   on_update: itemB(value)  # bei jedem Update von itemA. value entspricht vorigem Wert des Items itemA
   on_update: itemB = sh..prev_value()  # bei jedem Update von itemA. value entspricht vorigem Wert des Items itemA
```

  -> **msinn**: Ist in der Anwender-Doku in develop korrigiert. (10.03.18)