## Wie kann ich aus einer Logik heraus eine andere Logik aufrufen?  
**Antwort**: `sh.scheduler.trigger('logic_name', by='caller_name', source='text', dt=sh.now())`

- logic_name: Name der aufzurufenden Logik
- caller_name: Name der Logik, die den Aufruf durchführt
- source: Optional eine weitere Quellenangabe zum Auslöser des Aufrufes.

## Welche RRD Typen sind derzeit in sh.py unterstützt?   
Antwort: ?

## Das Schalten von KNX Aktoren aus der smartVISU funktioniert nicht
**Antwort**: Da sind drei unterschiedliche Tools involviert, die miteinander reden müssen:

1. **EIBD oder KNXD**: (welchen Deamon genutzt ist dabei nicht erheblich). Die Funktionsfähigkeit des Deamons kann mit dem Kommando GROUPSWRITE getestet werden. Solange das nicht funktioniert, kann auch die Ansteuerung aus SmartHomeNG und smartVISU nicht funktionieren.

2. **SmartHomeNG**: Damit SmartHomeNG mit dem KNX Bus reden kann, muss das KNX-Plugin richtig konfiguriert sein. Dieses erfolgt in der Datei /etc/plugin.conf.

    Um zu testen, ob SmartHomeNG mit dem KNX Bus redet, kann man Quick-and-Dirty in der Conf Datei bei dem Item das geschaltet werden soll, einen Eintrag value = 1 oder value = 0 ergänzen und SmartHomeNG neu starten. Dann sollte der KNX Aktor ein- bzw. ausschalten.

    Erst wenn diese Kommunikation funktioniert, macht es Sinn sich der Visu zuzuwenden.

3. **smartVISU**: Die smartVISU muss richtig konfiguriert sein, damit sie mit SmartHomeNG spricht. Sonst sieht es zwar aus, als würde sie schalten, tut sie aber nicht.

    Auf der Konfigurationsseite muss unter I/O-Connection folgendes eingetragen sein:
    - Driver: Smarthome.py
    - Address: <IP Adresse oder DNS Name der SmartHomeNG Installation>
    - Port: 2424
    - Realtime: on

    Wichtig: Der Eintrag **localhost** als Adresse funktioniert **nicht**!


