[MKS Wifi module - source of response forming](https://github.com/makerbase-mks/MKS-WIFI/blob/master/firmware_source/MksWifi/MksWifi.ino)

[Cura plugin (also example of response analysis in python)](https://github.com/makerbase-mks/mks-wifi-plugin/blob/master/MKSWifiPlugin/MKSOutputDevice.py)

when printing or paused, every 5 sec query 
    M27, M992, M994, M991, M997
or (with additional fw)
    M27, M992, M994, M991, M997, M115

when idle, every 5 sec query
    M991, M27, M997
or (with additional fw)
    M991, M27, M997, M115

Temperature format string:
    "T:%d /%d B:%d /%d T0:%d /%d T1:%d /%d @:0 B@:0\r\n"
- (int)gPrinterInf.curSprayerTemp[0]
- (int)gPrinterInf.desireSprayerTemp[0]
- (int)gPrinterInf.curBedTemp
- (int)gPrinterInf.desireBedTemp
- (int)gPrinterInf.curSprayerTemp[0]
- (int)gPrinterInf.desireSprayerTemp[0]
- (int)gPrinterInf.curSprayerTemp[1]
- (int)gPrinterInf.desireSprayerTemp[1])

Example:
    "T:23 /0 B:44 /60 T0:23 /0 T1:0 /0 @:0 B@:0"

MKS by itself parses incoming g-code, and when it is in defined subset - constructs a response with caching (5sec). Otherwise, it DOES send it to printer, but then if responses aren't in defined subset - they are dropped.

So, anything we do in addition to this subset, we have to do blind. 

As suggested by Cura plugin, any answers returned by MKS can be parsed without remembering what questions were asked.
