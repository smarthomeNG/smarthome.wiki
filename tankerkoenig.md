# Tankerkoenig

# Requirements / Basic Information (location of README)
This plugin requires lib requests. You can install this lib with: 
<pre>
sudo pip3 install requests --upgrade
</pre>

You need your own personal API key for TankerKoenig. For your own key register to https://creativecommons.tankerkoenig.de

README.md: https://github.com/smarthomeNG/smarthome/tree/develop/plugins/tankerkoenig

## Further possibilities: Integration of station list into SmartVISU:

### sh.py

logic.conf:
<pre>
[PetrolStationCSVLogic]
    filename = petrol_station_csv_logic.py
    cycle = 360
    crontab = init
</pre>
Logic "petrol_station_csv_logic.py":
<pre>
import csv

with open('/var/run/petrol_stations.csv', 'w') as csvfile:
    fieldnames = ['place', 'brand', 'houseNumber', 'street', 'id', 'lng', 'name', 'lat', 'price', 'dist', 'isOpen', 'postCode']
    writer = csv.DictWriter(csvfile, fieldnames=fieldnames)

    writer.writeheader()
    for element in sh.tankerkoenig.get_petrol_stations(sh._lat, sh._lon, 'diesel', 'price', rad='10'):
        writer.writerow(element)
</pre>