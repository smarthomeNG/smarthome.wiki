# Installation knxd

Zuerst die notwendigen Abhängigkeiten installieren: 

    sudo apt-get install debhelper cdbs automake libtool libusb-1.0-0-dev git-core build-essential libsystemd-daemon-dev dh-systemd 

Pthsem herunterladen, bauen und installieren:

    wget https://www.auto.tuwien.ac.at/~mkoegler/pth/pthsem_2.0.8.tar.gz
    tar xvzf pthsem_2.0.8.tar.gz
    cd pthsem-2.0.8
    dpkg-buildpackage -b -uc
    cd ..
    sudo dpkg -i libpthsem*.deb 

knxd herunterladen, bauen und installieren:

    git clone https://github.com/knxd/knxd.git
    cd knxd
    dpkg-buildpackage -b -uc
    cd ..
    sudo dpkg -i knxd_*.deb knxd-tools_*.deb 

knxd Konfiguration für Debian Jessie:

Die Konfigurationsdatei für knxd anpassen:

    sudo vi /etc/knxd.conf

dann die Parameter anpassen:

    KNXD_OPTS=="-u /tmp/eib -i -b ipt:192.168.0.XX"

knxd Status kann man mit dem Befehl überprüfen:

    /etc/init.d/knxd status


Damit knxd beim Start ausgeführt wird, ist noch eine Anpassung notwendig:

    sudo vi /etc/default/knxd

dann folgende Einträge anpassen:

    START_KNXD=YES 
