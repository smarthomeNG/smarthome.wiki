# Besonderheiten der Installation auf einem Intel NUC DN2820FYKH

Bei der Installation von Debian Jessie werden einige fehlende Firmwarecodes angemeckert. Es funktioniert zwar auch ohne diese aber wenn es ein paar weniger Fehlereinträge gibt ist das angenehm:

Nach der Installation anpassen der Sourcen:

```
sudo nano /etc/apt/sources.list
```

dort einfügen

```
# for firmware updates
deb http://ftp.de.debian.org/debian/ jessie non-free
```

allerdings nur, wenn diese Zeile nicht in ähnlicher Form schon dort steht. Wichtig ist das ``non-free`` am Ende. Damit wird ``sudo apt-get update`` der Speicherort der nicht freien Firmware Pakete bekanntgegeben.

Danach bitte ``sudo apt-get update`` durchführen um aie Paketliste zu aktualisieren.

Beim NUC fehlen laut Installation unter anderem:

* iwlwifi-7260-9.ucode
* iwlwifi-7260-8.ucode
* rtl_nic/rtl8168g-2.fw

aber auch (wie es nach fertiger Installation mit ``dmesg`` festzustellen ist)

* intel/ibt-hw-37.7.10-fw-1.80.2.3.d.bseq
* intel/ibt-hw-37.7.bseq

Diese Firmware installieren wir nun mit 

```
sudo apt-get install firmware-iwlwifi firmware-realtek
```

Und schon hat es einige Fehlereinträge via ``dmesg`` weniger.

Was bisher ohne Lösung ist, ist das Problem, das sich einige NUC mit ``sudo poweroff`` oder ``sudo shutdown -P`` tunterfahren lassen, andere aber nicht.