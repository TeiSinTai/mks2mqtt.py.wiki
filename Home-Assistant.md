# Home assistant
I want this to work with Home Assistant, so HA MQTT discovery is included. 

## sensor list
- _availability_ (not implemented yet)
- sensor: current extruder temperature (class: temperature)
- sensor: current bed temperature (class: temperature)
- sensor: target extruder temperature (class: temperature) 
- sensor: target bed temperature (class: temperature) 
- sensor: elapsed print time (class: generic)
- sensor: print progress (%)
- binary_sensor: idle/running (pause/resume) (class: running) to be remade into switch
- binary_sensor: file loaded (Idle/Loaded)
- sensor: current filename (generic)
- _sensor: firmware_ (generic) (not implemented yet)
- device_automation: event
