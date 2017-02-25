# Zeiteinstellung mit timedatectl

Bei modernen Linux wie z.B. Debian Jessie (8.x) kann über einen Daemon automatisch die Zeit mit einem oder mehreren Zeitserver synchronisiert werden. Das ist Out-of-the-box gleich dabei und muß nur konfiguriert und aktiviert werden. Dazu den Editor anwerfen z.B. mit ``sudo nano /etc/systemd/timesyncd.conf`` und dort das Kommentarzeichen ``#`` vor dem Schlüsselwort ``Servers`` entfernen. Wer mag, kann in die Liste noch einen oder mehrere Zeitserver der Physikalisch Technischen Bundesanstalt mit aufnehmen. (ptbtime1.ptb.de, ptbtime2.ptb.de, ptbtime3.ptb.de)

Dann muß der Daemon noch gestartet werden mit ``timedatectl set-ntp true``. Ob der Daemon richtig läuft kann man ``timedatectl status`` überprüfen.

## Nicht unter Raspberry Pi nutzen
Der Daemon schreibt bei jeder Synchronisation auf die lokale Datei ``/var/lib/systemd/clock``. Da diese leider fest im Code steckt und nicht geändert werden kann ist das schlecht für die SD-Karten im Pi. Auch wenn man ein Read-only Dateisystem betreiben möchte klappt das leider so nicht. Daher ist in diesem oder ähnlich gelagertem Fall eher ntpd oder openntp zu nutzen.