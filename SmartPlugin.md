# Grundlagen
Mit SmartHomeNG Release 1.2 wird das sog. SmartPlugin eingeführt. Jedes SmartHomeNG Plugin kann dafür von der Klasse SmartPlugin erben:

```python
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

`ALLOW_MULTIINSTANCE` sagt aus, ob das SmartPlugin multiinstanzfähig ist. Der Wert des Attributs kann über die Methode  `is_multi_instance_capable()` abgefragt werden.

Um ein Plugin multiinstanzfähig zu nutzen, muss jede Instanz des Plugins in der `plugin.conf` mit einem Wert `instance = <instance_name>` versehen werden.

Über die Methode `get_info()` können Pluginname, Version und Instanzname abgerufen werden. Über `get_instance_name()` kann der Instanzname, über `get_version()` die Version des Plugins gezielt abgefragt werden. Das [Backend Plugin](https://github.com/smarthomeNG/smarthome/blob/develop/plugins/backend/README.md) zeigt die Werte grafisch unter dem Reiter "Plugins" an. 

Für das Logging bitte am neuen [Loggingkonzept](https://github.com/smarthomeNG/smarthome/wiki/Logging#pluginentwicklung)  orientieren.

# Multiinstanzfähigkeit von Plugins
Instanzabhängige Itemattribute werden mit einen @ an die jew. Instanz des Plugins gebunden:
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

Oder im neuen Konfigurationsformat:

```yaml
[...]
    wan:
        connection_status:
            type: str
            visu_acl: ro
            avm_data_type@fritzbox_7490: wan_connection_status
[...]
```

Um auf ein Instanzattribut zu prüfen bzw. auf den Wert des Instanzattributs eines Items aus dem Plugin zugreifen zu können, werden die Funktionen `has_iattr` und `get_iattr_value` verwendet. 

```python
def has_iattr(self, conf, attr):
    """
        checks item conf for an attribute
        :rtype: Boolean 
    """
    if self.__get_iattr(attr) in conf or "%s@*"%attr in conf:
        return True
    return False
    
def get_iattr_value(self, conf, attr):
    """
        returns value for an attribute from item config
    """
    __value = None
    __attr = self.__get_iattr(attr)
    if __attr in conf:
        __value = conf[__attr] 
    elif "%s@*"%attr in conf:
        __value = conf["%s@*"%attr]
    return __value
```

Am Beispiel des AVM Plugins ginge das also bspw. wie folgt:

```python
self.get_iattr_value(item.conf, 'avm_data_type')
```

Wird im Plugin ein scheduler verwendet, nimmt er wie im folgenden Beispiel automatisch den Namen der jew. Plugin-Instanz an:

```python
self._sh.scheduler.add(__name__, self._update_loop, prio=5, cycle=self._cycle, offset=2)
```

# Zugriff auf Methoden aus utils.py
Die SmartPlugin Klasse erbt die Methoden der Klasse Utils aus [/lib/utils.py](https://github.com/smarthomeNG/smarthome/blob/master/lib/utils.py). Hier sind auf Stand von SmartHomeNG Release 1.2 folgende Hilfsfunktionen definiert, die primär bei der Pluginentwicklung benötigt werden. Die Funktionen können direkt im Plugin aufgerufen werden:

| Funktion | Beschreibung | 
| ------------- |:-------------|
| to_bool()     | Konvertiert einen Wert in einen boolean. Hilfreich bspw. bei der Verarbeitung von Werten aus der `plugin.conf` in der `__init__` Methode eines SmartPlugins. Mögliche Werte für True: "yes", "y", "true", "t", "1". Mögliche Werte für False: "no",  "n", "false", "f", "0". Anmerkung: Varianten in Großbuchstaben sind ebenfalls erlaubt. |
| is_float(string), is_int(string) | Prüft, ob ein String einen float oder int repräsentiert. |
| is_ip(string) | Prüft, ob ein String eine IP Adresse repräsentiert. |
| is_mac(mac) | Prüft, ob ein String eine MAC Adresse repräsentiert. |

**Beispiel der to_bool() am AVM Plugin:**

Aus `plugin.conf`: 

```ssl = True```

`__init__` Methode des Plugins:

```ssl = self.to_bool(ssl)```

# Ausgewählte Beispiele für SmartPlugins

```MI``` steht für Multiinstanz-Fähigkeit

* [[avm|https://github.com/smarthomeNG/plugins/tree/master/avm]] ```MI```
* [[backend|https://github.com/smarthomeNG/plugins/tree/master/backend/README.md]]
* [[enigma2|https://github.com/smarthomeNG/plugins/tree/master/enigma2]] ```MI```
* [[wol|https://github.com/smarthomeNG/plugins/tree/master/wol/README.md]] (sehr minimalistisches Beispiel, gut, um in die Materie hineinzukommen!)

Weitere Beispiele siehe Liste unter [Plugins](Plugins)

# Eigenes Plugin schreiben

Als gute Basis um ein eigenes Plugin zu schreiben kann ein bereits vorhandenes (aktuelles) Plugin dienen wie z.B. das wol Plugin oder aber auch eine Kopie von ```/dev/sample_plugin/``` (https://github.com/smarthomeNG/smarthome/blob/master/dev/sample_plugin/).
