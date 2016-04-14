# AVM
## Requirements

This plugin has no requirements or dependencies. It is completely based on the TR-064 interface from AVM (http://avm.de/service/schnittstellen/)

I have tested it with a FritzBox 7490 (FRITZ!OS 06.51), a FRITZ! WLAN Repeater 1750E (FRITZ!OS 06.32) and a WLAN Repeater 300E (FRITZ!OS 06.30).

Thread to the plugin:
https://knx-user-forum.de/forum/supportforen/smarthome-py/934835-avm-plugin

Access to Fritzbox CallMonitor:
The CallMonitor of the FRITZ!Box is a service running on port 1012 and provides information on incoming, outgoing, and active calls. It can be viewed by doing a `telnet fritz.box 1012`. The CallMonitor needs to be activated via calling `#96*5*` on a phone, which is directly connected to the FritzDevice. The CallMonitor can be again deactivated by calling `#96*4*`.  
The MonitoringService (a dedicated thread of this plugin, which listens to the CallMonitor) currently is able to detect the last incoming and the last outgoing call. It is not 100% possible to detect the last missed call, so this feature is not available. 

README.md: [README.md](https://github.com/smarthomeNG/smarthome/tree/develop/plugins/avm#avm)