# Grundlagen
Mit SmartHomeNG Release 1.2 wird das sog. SmartPlugin eingeführt. Jedes SmartHomeNG Plugin kann dafür von der Klasse SmartPlugin erben:
```
 from lib.model.smartplugin import SmartPlugin
 [...] 
 class MySmartPlugin(SmartPlugin):
    PLUGIN_VERSION = "1.1.2"
    ALLOW_MULTIINSTANCE = True
 [...] 
```

Jedes SmartPlugin muss zudem die Attribute PLUGIN_VERSION und ALLOW_MULTIINSTANCE setzen.

`PLUGIN_VERSION` gibt die Versionsnummer des Plugins vor, wie unter "[/smarthomeNG/smarthome/wiki/Versionsnummern](/smarthomeNG/smarthome/wiki/Versionsnummern)" definiert. Die ersten beiden Stellen geben daher die Version von SmartHomeNG vor, die dritte Stelle die des Plugins. 
Im Beispiel also SmartHomeNG Version 1.1, Plugin Version 2.

`ALLOW_MULTIINSTANCE` sagt aus, ob das SmartPlugin multiinstanzfähig ist. Um ein Plugin multiinstanzfähig zu nutzen, muss jede Instanz des Plugins in der `plugin.conf` mit einem Wert `instance = <instance_name>` versehen werden.

# Multiinstanzfähigkeit von Plugins
Instanzabhängige Itemattribute werden dann mit einen @ an die jew. Instanz gebunden. Bspw.:
`<item_attribute>@<instance_name> = xyz`. Konkret bspw. beim AVM Plugin:
```
[...]
[[wan]]   
    [[[connection_status]]]
        type = str
        visu_acl = ro
        avm_data_type@fritzbox_7490 = wan_connection_status
[...]
```
Um auf den Wert eines Instanzattributs eines Items aus dem Plugin zugreifen zu können, wird die Funktion `get_iattr_value` verwendet. Am Beispiel des AVM Plugins bspw. so:
```
self.get_iattr_value(item.conf, 'avm_data_type')
```

Wird im Plugin ein scheduler verwendet, nimmt er wie im folgenden Beispiel automatisch den Namen der jew. Plugin-Instanz an:
``` 
self._sh.scheduler.add(__name__, self._update_loop, prio=5, cycle=self._cycle, offset=2)
```