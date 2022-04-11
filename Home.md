This project was born from my desire to have more monitoring over new 3d printer, Flying Bear Reborn. This printer have WiFi capability, implemented through MKS module. Support for MKS is in Cura, so I can send sliced jobs to printer wirelessly and start them. But for long jobs I want notifications about progress, and I want them in different places. This requires integration of MKS into home infrastructure, and optimal way is to connect to MQTT. Best implementation would have been to include MQTT directly in MKS firmware, but I don't want to mess with it, at least right now.

All my tests are done with Flying Bear Reborn.

MKS is, basically, a TCP socket proxy to serial port on printer board, with subset of G-code as language. Standard port is 8080. On port 80 is a web-interface, used for file upload (in a format of POST requests). It can be used with curl, for example,
 `curl -H "Content-Type: application/octet-stream" --data-binary @filename.gcode http://printer.local/upload?X-Filename=filename.gcode`

Testing suggests that MKS is single client oriented, when someone is already connected, additional clients can only work 
while there is a gap between commands being sent on main channel. Otherwise additional clients are disconnected as data comes from main connection. 

Thus a good approach to monitor printer through MKS would be to create a TCP proxy sitting between MKS and any other client (for example, Cura) with 
additional scheduled commands inserted whenever there is a pause (for example, when Cura is disconnected). While it is connected, we can get all information
we need from MKS responses to Cura requests.

To understand how it works and what can we do, some [[source analysis]] was performed, both for MKS itself and Cura plugin for it.

MKS uses a limited [[subset of G-code]], but that doesn't mean that all other commands are filtered - they just can't return any output. So, it is possible to send any command to printer, but you can't request any data from it outside of aforementioned subset.

Initially, I wanted to create a caching proxy architecture, with cache staleness for every implemented request, invalidation and other bells and whistles. That wasn't working so well, so I simplified it to dumb scheduling of commands and dealing with whatever is received from printer in no particular order. Some of that was affected by looking at MKS-WiFi Cura plugin, which is written in python, and was used in parts of response parsing.

With [[MQTT]], I wanted [[Home Assistant]] compatibility, which dictated some of topic layout. Through HA, I can get to Telegram (actually, I use [MQTT2Telegram bridge](https://github.com/extinctpotato/mqtt-telegram-bridge), because I blocked direct Internet access for HA machine), thus receiving notifications about printer status on my phone. 

[[Ideas]]

[[Test-0.1]]





