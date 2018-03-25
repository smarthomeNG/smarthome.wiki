## knxd 0.10

__Achtung:__
__knxd 0.10 ist veraltet, bitte wenn möglich neue Versionen nutzen!__

Die folgenden Installationsschritte beziehen sich also auf **Version 0.10**.
In dieser Version gibt es bekannte Probleme wie z.B. die Schwierigkeiten
den knxd als Schnittstelle für die Programmierung mit der ETS5 zu nutzen
oder aber auch Timing-Probleme mit USB Schnittstellen.

### Abhängigkeiten installieren

Zunächst einige grundlegende Tools installieren:

```
sudo apt-get install git-core build-essential cdbs
```

### pthsem herunterladen, bauen und installieren

Für **pthsem-2.0.8** brauchen wir noch ein wenig Hilfe durch debhelper

```
sudo apt-get install debhelper
```

Bei Neuinstallation von Raspbian "2016-05-10-raspbian-jessie-lite" (und vermutlich den Nachfolgeversionen ebenfalls) wird noch folgedes Paket benötigt:

```
sudo apt-get install debsums
```

Download der Quellen für pthsem:

```
wget https://www.auto.tuwien.ac.at/~mkoegler/pth/pthsem_2.0.8.tar.gz
tar xzf pthsem_2.0.8.tar.gz
cd pthsem-2.0.8
```

Das Paket erstellen lassen (bitte **ohne** sudo!):

```
dpkg-buildpackage -b -uc
```

Bei der Paketerstellung scrollen jede Menge Meldungen über den Bildschirm. 
Wichtig ist, das am Ende der Paketerstellung keine Fehler gemeldet wurden. Nun müssen die Pakete noch installiert werden:

```
cd ..
sudo dpkg -i libpthsem*.deb
```

### knxd sourcen laden und compilieren

Nun die Dateien für den knxd laden:

```
git clone https://github.com/knxd/knxd.git
cd knxd
git checkout v0.10
```

Erstellt automatisch configure-Skripte

```
sudo apt-get install autoconf 
```

<!---
Werkzeug zum Erzeugen von Makefiles, die den GNU-Standards folgen 
(ist hier bereits installiert worden)

```
sudo apt-get install automake 
```

--->


Generisches Skript zur Unterstützung von Bibliotheken 

```
sudo apt-get install libtool 
```

Bibliothek zum Programmieren von USB-Anwendungen ohne  Kenntnis der Linux-Kernel-Interna 

```
sudo apt-get install libusb-1.0-0-dev
```

Pkg-config ist ein System zur Verwaltung von Schaltern für die Übersetzung und Verknüpfung von Bibliotheken,
das mit automake und autoconf arbeitet.

```
sudo apt-get install pkg-config
```

Die Bibliothek sd-daemon stellt eine Referenzimplementierung mehrerer APIs für neuartige Daemons bereit, 
wie sie vom Initialisierungssystem systemd implementiert werden 

```
sudo apt-get install libsystemd-daemon-dev
```
Hinweis: Bei der Installation auf Ubuntu 16.04 funktionierte der o.g. Befehl nicht, es wurden folgende Pakete vorgeschlagen.
```
sudo apt-get install libsystemd-dev:i386 libsystemd-dev
```

debhelper-Erweiterung zur Behandlung von systemd-Dateien 

```
sudo apt-get install dh-systemd
```

Jetzt noch übersetzen und das Paket schnüren:

```
dpkg-buildpackage -b -uc
```

Wichtig ist ebenfalls, das am Ende der Paketerstellung keine Fehler gemeldet wurden. Nun noch installieren:

```
cd ..
sudo dpkg -i knxd_*.deb knxd-tools_*.deb
```

Nun muß die Konfiguration des knxd für die zu verwendende Schnittstelle angepasst werden. Dazu muß bei Systemen mit systemd die Datei /etc/knxd.conf bearbeitet werden:

```
sudo nano /etc/knxd.conf
```

Die Originalzeile **KNXD_OPTS="-u /tmp/eib -b ip:"** am besten auskommentieren und in der Zeile darunter dann die gewählten Parameter eintragen.

Details zu Schnittstellen finden sich auf der [Github-Seite vom knxd](https://github.com/knxd/knxd). Das **-c** ist für den knxd eigenen Cache. Danach folgen die Optionen für die Verwendung der Schnittstelle:

* IP Schnittstelle: **KNXD_OPTS="-c -b ipt:_IP der knx Schnittstelle_"**
* IP Router: **KNXD_OPTS="-c -b ip:_IP des knx Routers_"**
* USB-Interface: Bitte [Wiki zum knxd](https://github.com/knxd/knxd/tree/v0.10) konsultieren.

Es kann sein, das bei KNXD_OPTS hinter dem **-c** bei einigen Interfaces noch ein **--no-tunnel-client-queuing** eingefügt werden muß um Telegrammverlust bei hohen Lasten zu minimieren. Es wird damit zwischen den Paketen eine kleine Pause eingelegt um ein überfahren der Schnittstelle zu vermeiden. (Es wird am knxd gearbeitet, um diese Pause konfigurierbar zu machen, insofern kann der Parameter sich irgenwann als unnötig erweisen)
