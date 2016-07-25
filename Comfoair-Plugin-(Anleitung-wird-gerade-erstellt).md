# Comfoair Plugin (Anleitung wird gerade erstellt) 

Das Comfoair Plugin bietet Zugriff auf eine Zehnder Comfoair 350 oder 500 über einen RS232-IP-Adapter oder direkt über die RS232-Schnittstelle.

## Grundvoraussetzungen
### Für den Betrieb wird benötigt:
* PC (Intel NUC, Raspberry Pi, etc.) auf dem SmarthomeNG installiert ist und läuft
* Zehnder Comfoair 350 oder 500
* ein RS232-Crossover-Kabel
* Bei direkter Anbindung eine RS232-Schnittstelle am PC
* bei indirekter Anbindung ein RS232-IP-Adapter + LAN-Kabel

**Wichtig:** 
Es darf immer nur entweder der Zugriff über die Zehnder-Steuerung (ComfoSense etc.) oder das Plugin erfolgen. Nie beides zusammen. Falls beide Steuerungsarten abwechselnd gewünscht werden, könnte mit einer zwischengeschalteten RS232-Switchbox manuell umgeschaltet werden.

## Für das Plugin benötigte Python-Methoden
* Serial
* logging
* socket
* time
* serial
* re
* threading
* commands (Eigene Methode für dieses Plugin)

Bei Problemen unbedingt im Logfile von SmarthomeNG kontrollieren, ob eine Methode beim Start des Plugins nicht gefunden wurde und gegebenenfalls nachinstallieren.

## Plugin Konfigurationsparameter
Je nachdem ob eine direkte (über RS232-Schnittstelle) oder indirekte (über RS232-IP-Adapter) Verbindung aufgebaut werden soll müssen die entsprechenden Zeilen auskommentiert werden. 
Das Plugin kann über die folgende Konfiguration in der Datei /usr/local/smarthome/etc/plugins.conf akitviert werden.
Das Beispiel zeigt die indirekte Anbindung unter Verwendung einer RS232-IP-Schnittstelle. 

```
 [comfoair]
    class_name = ComfoAir
    class_path = plugins.comfoair
    kwltype = comfoair350       # Je nach Typ "comfoair350" oder "comfoair500" eintragen
    host = 192.168.*.*          # Hier wird die IP-Adresse der RS232-IP-Schnittstelle angegeben
    port = 5555                 # Hier den Port der RS232-IP-Schnittstelle angeben
    #serialport = /dev/ttyUSB0  # Bei direkter RS232-Verbindung hier die Schnittstellenparameter angeben
```

## Kommandos 

### comfoair_send
Changes to this item result in sending the configured command to the KWL system. The command is complemented by the item value in a pre-configured way (see commands.py).

e.g. comfoair_send = WriteVentilationLevel

### comfoair_read
The item value should be read by using the configured command.

e.g. comfoair_read = ReadVentilationLevel

### comfoair_read_afterwrite
A timespan (seconds) can be configured. If a value for this attribute is set, the plugin will wait the configured delay after the write command and then issue the configured read command to update the items value. This attribute has no default value. If the attribute is not set, no read will be issued after write.

e.g. comfoair_read_afterwrite = 1 # seconds

### comfoair_read_cycle
With this attribute a read cycle for this item can be configured (timespan between cycles in seconds).

e.g. comfoair_read_cycle = 3600 # every hour

### comfoair_init
If this attribute is set to a value (e.g. 'true'), the plugin will use the read command at startup to get an initial value.

e.g. comfoair_init = true

### comfoair_trigger
This attribute can contain a list of commands, which will be issued if the item is updated. Useful for instance: If the ventilation level is changed, get updated ventilator RPM values.

e.g. comfoair_trigger = ReadSupplyAirRPM | ReadExtractAirRPM

### comfoair_trigger_afterwrite
A timespan (seconds) can be configured. After an update to this item, the commands configured in comfoair_trigger will be issued. Before triggering the here configured delay will be waited for. Default value: 5 seconds.

e.g. comfoair_trigger_afterwrite = 10 # seconds

## Protokollbeschreibung 
Die Protokollbeschreibung ist unter [diesem Link](http://www.see-solutions.de/sonstiges/Protokollbeschreibung_ComfoAir.pdf) verfügbar.

## Beispiel für KWL.conf (inkl. Autogenerator)
```
[kwl]
name = KWL
sv_page = room
sv_img = vent_ventilation_control.svg
    
	[[level]]
        type = num
		visu_acl = rw
        comfoair_send = WriteVentilationLevel
        comfoair_read = ReadCurrentVentilationLevel
        comfoair_read_afterwrite = 1 # Sekunden
        comfoair_trigger = ReadSupplyAirRPM
        comfoair_trigger_afterwrite = 6 # Sekunden
        comfoair_init = true
        sqlite = yes
        sv_widget = {{ basic.button('Stufe0', 'kwl.level', '1', '', '1', 'midi') }} {{ basic.button('Stufe1', 'kwl.level', '2', '', '2', 'midi') }} {{ basic.button('Stufe2', 'kwl.level', '3', '', '3', 'midi') }} {{ basic.button('Stufe3', 'kwl.level', '4', '', '4', 'midi') }}
			
    [[extractair]]
        [[[rpm]]]
            type = num
            comfoair_read = ReadExtractAirRPM
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
			sv_widget = {{ basic.value('Drehzahl1', 'kwl.extractair.rpm', 'Umdrehungen') }}	
			
        [[[level]]]
            type = num
            comfoair_read = ReadExtractAirPercentage
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
			sv_widget = {{ basic.value('StufeAktuell', 'kwl.level', '= Aktuelle Stufe') }}	
		
    [[supplyair]]
        [[[rpm]]]
            type = num
            comfoair_read = ReadSupplyAirRPM
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
			sv_widget = {{ basic.value('Drehzahl2', 'kwl.supplyair.rpm', 'Umdrehungen') }}
			
        [[[level]]]
            type = num
            comfoair_read = ReadSupplyAirPercentage
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
			
    [[filter]]
        [[[reset]]]
            type = bool
            comfoair_send = WriteFilterReset
			
    [[temp]]
        [[[comfort]]]
            type = num
            visu_acl = rw
            comfoair_send = WriteComfortTemperature
            comfoair_read = ReadComfortTemperature
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
			sv_widget = {{ device.rtr('comforttemp', 'Comfort-Temperatur', 'kwl.temp.comfort', 'kwl.temp.comfort', '', '', '', '', '', '1') }}

        [[[freshair]]]
            type = num
            comfoair_read = ReadFreshAirTemperature
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
            sqlite = yes
			sv_widget = {{ basic.value('Frischluft-Aussen', 'kwl.temp.freshair', '°C') }}
			
        [[[supplyair]]]
            type = num
            comfoair_read = ReadSupplyAirTemperature
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
            sqlite = yes
			sv_widget = {{ basic.value('Zuluft-Innen', 'kwl.temp.supplyair', '°C') }}
			
        [[[extractair]]]
            type = num
            comfoair_read = ReadExtractAirTemperature
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
            sqlite = yes
			sv_widget = {{ basic.value('Abluft-Innen', 'kwl.temp.extractair', '°C') }}
			
        [[[exhaustair]]]
            type = num
            comfoair_read = ReadExhaustAirTemperature
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
            sqlite = yes
			sv_widget = {{ basic.value('Absaugluft-Aussen', 'kwl.temp.exhaustair', '°C') }}
			
        [[[preheater]]]
            type = num
            comfoair_read = ReadPreHeatingTemperature
            comfoair_read_cycle = 60 # Sekunden
            comfoair_init = true
			
    [[bypass]]
        type = num
        comfoair_read = ReadBypassPercentage
        comfoair_read_cycle = 600 # Sekunden
        comfoair_init = true
		sv_widget = {{ basic.value('BypassProzent', 'kwl.bypass', '%') }}	
		
    [[preheater]]
        type = num
        comfoair_read = ReadPreHeatingStatus
        comfoair_read_cycle = 600 # Sekunden
        comfoair_init = true
        sv_widget = {{ basic.value('VorheizungProzent', 'kwl.preheater', '%') }}  
        
    [[operatinghours]]
        [[[away]]]
            type = num
            comfoair_read = ReadOperatingHoursAway
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			
        [[[low]]]
            type = num
            comfoair_read = ReadOperatingHoursLow
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			
        [[[medium]]]
            type = num
            comfoair_read = ReadOperatingHoursMedium
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			
        [[[high]]]
            type = num
            comfoair_read = ReadOperatingHoursHigh
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			
        [[[antifreeze]]]
            type = num
            comfoair_read = ReadOperatingHoursAntiFreeze
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			sv_widget = {{ basic.value('Vereisungsschutz', 'kwl.operatinghours.antifreeze', 'Stunden') }}
			
        [[[preheater]]]
            type = num
            comfoair_read = ReadOperatingHoursPreHeating
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			sv_widget = {{ basic.value('Vorheizregister', 'kwl.operatinghours.preheater', 'Stunden') }}
			
        [[[bypass]]]
            type = num
            comfoair_read = ReadOperatingHoursBypass
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			sv_widget = {{ basic.value('Bypass', 'kwl.operatinghours.bypass', 'Stunden') }}
			
        [[[filter]]]
            type = num
            comfoair_read = ReadOperatingHoursFilter
            comfoair_read_cycle = 3600 # Sekunden
            comfoair_init = true
			sv_widget = {{ basic.value('Filter', 'kwl.operatinghours.filter', 'Stunden') }}
```
Damit sollten erste Gehversuche möglich sein...
