# Konfiguration

## Beispiel: Host IP: 192.168.178.100, Port für CLI Zugriff: 2323
etc/plugins.conf

[cli]<br/>
    class_name = CLI<br/>
    class_path = plugins.cli<br/>
    ip = 192.168.178.100<br/>
    port = 2323<br/>
    update = True<br/>

## Zugriff auf die Commandline via Windows / Putty

In Putty bitte folgende Settings beachten, damit der Zugriff auf das CLI Plugin funktioniert:

Session:<br/>
- Connection type -> RAW wählen (nicht Telnet!)<br/>
- Host Namen des Servers eintragen, Port 2323 (oder wie er in der plugin.conf konfiguriert ist)<br/>

Terminal:<br/>
- Implicit CR in every LF -> Haken setzen<br/>

Connection - Telnet:<br/>
- Keyboard sends Telnet special commands -> Haken setzen<br/>
- Return key sends Telnet New Line instead of ^M -> Haken entfernen<br/>