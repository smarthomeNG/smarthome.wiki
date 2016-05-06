This plugin allows sending magic wake on LAN packets from SmartHomeNG on status change of an item.


At fist you have to activate the plugin in `etc/plugins.conf` 
```
[wakeonlan]
    class_name = WakeOnLan
    class_path = plugins.wol
``` 
From this moment you can use in your item config the `wol_mac` attribute.
```
[wakeonlan_item]
    type = bool
    wol_mac = 01:02:03:04:05:06
```
On change of the item value to `True` SmartHomeNG sends a magic packet to this mac and wake up your device.  

As separator in the mac adress you can use `-`, `:` and spaces ` ` 
```
wol_mac = 01:02:03:04:05:06
```
```
wol_mac = 01-02-03-04-05-06
```
or don't use any separators:
```
wol_mac = 010203040506
```
