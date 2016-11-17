# Wichtig
Diese Liste soll eine Sammlung von Beispielkonfigurationen verschiedenster Schnittstellen liefern. Sie ersetzt nicht die Dokumentation von knxd auf dem Git-Repository. Sie ist in Lieferanten und danschliessend deren Schnittstellen gegliedert. Bei den Beispielen bitte bei "IP-Adresse" die IP der Schnittstelle / des Routers angeben (bspw. 192.168.178.30).

# Beispielkonfigurationen


## busware.de

### TPUART USB Modul

### RTC-Onewire-TPUART Erweiterung für Raspberry Pi (ROT)


## MDT

### SCN-IP000.01
`knxd -c -S -D -R -T -i --no-tunnel-client-queuing ipt:192.168.2.232`

### SCN-IP100.02
`KNXD_OPTS="-u /tmp/eib -i -b ipt:IP-Adresse"`

### SCN-USBR.01


## Weinzierl

### KNX USB Interface 311

### KNX USB Interface 312

### KNX USB Interface 330

### KNX IP Interface 730
`KNXD_OPTS="-e 0.0.0 -c --no-tunnel-client-queuing -b ipt:IP-Adresse -D -R -T -S"`

### KNX IP Interface 731

### KNX IP Interface 732

### KNX IP Interface 740 wireless

### KNX IP Router 750 

### KNX IP Router 751

### KNX IP Router 752

### KNX IP Linemaster 760

### KNX IP Linemaster 762