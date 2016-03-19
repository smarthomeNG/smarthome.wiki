# Installation knxd

Zuerst werden die notwendigen Abhängigkeiten installiert: 

    sudo apt-get install debhelper cdbs automake libtool libusb-1.0-0-dev git-core build-essential libsystemd-daemon-dev dh-systemd 

Pthsem herunterladen, bauen und installieren:

    wget https://www.auto.tuwien.ac.at/~mkoegler/pth/pthsem_2.0.8.tar.gz
    tar xzf pthsem_2.0.8.tar.gz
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

knxd für Debian Jessie konfigurieren:

Die Konfigurationsdatei bei Jessie hat sich wegen der Nutzung von systemd geändert:

    sudo vi /etc/knxd.conf

dann folgende Einträge anpassen:

    KNXD_OPTS=="-u /tmp/eib -u /var/run/knx -i -b ipt:192.168.188.XX"

knxd Status überprüfen

    /etc/init.d/knxd status


knxd autostart einrichten

    sudo vi /etc/default/knxd

dann folgende Einträge anpassen:

    START_KNXD=YES 
