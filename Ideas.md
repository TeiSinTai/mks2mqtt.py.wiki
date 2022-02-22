We have clients with requests, printer with responses, four printer states (idle/printing/paused/not available), two client-side states (zero/non-zero attentive clients).

We have limited subset of g-code, so limited, that we can, in fact, cache printer replies...

As I want this to work with HA, we need to rework some statuses... Basically, we have 2 binary sensors and 1 switch.

Also, we have 3 modes: 
- standalone, when we connect to printer without listening to clients, 
- proxy_8080, when we connect to printer and listen to clients only on port 8080 (if clients want to upload files, they either should connect to printer directly, or someone need to provide means to do so outside of this app
- proxy_full, when there are two forwarded ports, 80 and 8080.

Basic flow should be:
- start, try to connect to printer (state "Not available"), listen for clients
- connected to printer - change availability state to available, start queue processing
- disconnected from printer - change availability to N/A, reconnect
- get client requests - parse, if status command - check update time, if less then cache_param for that request - return cached response, otherwise enqueue with client IP.
Filter commands according to state: when not available, block all, when printing - block M20, M115, M23. On blocked commands, return "failed". Maybe create a lock, so it can be done when needed...
- if there are commands in queue - take first, take notice of active request (client IP, command), send to printer
- if there aren't commands in buffer, and time from last update is more then active update_interval, request update (FIXME we need several commands for update)
- get printer response - parse, send to client (if it was client-requested), react to parsed response (change state Idle/Printing, set temperatures)
- on status change (idle/printing) change update_interval (idle update 30s, printing update >5s? configurable)