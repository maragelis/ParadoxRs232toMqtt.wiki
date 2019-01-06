Set hassio flag to 1 :

paradoxdCTL/out/zoneX where x is zone number from 1-32

paradoxdCTL/out/zoneX has value ON and OFF

paradoxdCTL/out/state has values:`br`

disarmed
armed_home
armed_away
triggered

so in hassio

https://www.home-assistant.io/components/binary_sensor.mqtt/

binary_sensor:

platform: mqtt
name: "Window Contact Sensor"
state_topic: "paradoxdCTL/out/zone1"
qos: 0
device_class: motion

platform: mqtt
name: "DOOR Contact Sensor"
state_topic: "paradoxdCTL/out/zone2"
qos: 0
device_class: door

also https://www.home-assistant.io/components/alarm_control_panel.mqtt/

alarm_control_panel:

platform: mqtt
state_topic: "paradoxdCTL/out/state"