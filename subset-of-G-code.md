[Official documentation for WiFi module](https://github.com/makerbase-mks/MKS-WIFI/blob/master/Transfer%20protocal%20%20between%20ESP%20and%20MCU.docx) (Docx)

## commands used in existing work by Blooof
- M997 print status 
- M994 current printing file (when printing)
- M992 elapsed print time (when printing)
- M27 job completion in percent
- M105 temperature report
## commands that Cura uses, in addition to M997, M994, M992, M27, M105
- M20 file list
- M23 select file from SD card
- M24 start or resume SD print

There are more, in Cura interface there are buttons for motor control (homing, moving, lock/unlock, fans on/off...)

## commands that should be interesting 
- M114 current position - didn't work in my tests (not in documentation)
- M25 pause SD print
- M112 emergency stop (not in doc)
- M412 filament runout sensor status - didn't work in my tests (not in doc)
- M524 abort SD print (not in doc)
- M26 stop SD print
- M115 get firmware version. Useless, doesn't contain version number, only can be ROBIN, TFT24, TFT28. Flying Bear Reborn have TFT28.
- M991 (copy of M105)

## Full list of supported commands (actually, not full)
- M20 request, difficult to cache (file list, with directory traversing)
- M23 command (select file)
- M24 command (start/resume)
- M25 command (pause)
- M26 command (stop)
- M27 request (print progress, cacheable, 5s)
- M105 request (temperature, cacheable, 5s)
- M115 request (firmware, cacheable forever)
- M991 request (temperature, cacheable, 5s)
- M992 request (elapsed print time, cacheable, 5s?)
- M994 request (current file, cacheable while printing!)
- M997 request (print status, cacheable, 5s)