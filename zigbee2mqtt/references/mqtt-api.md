# MQTT API Reference

Complete MQTT topic and payload documentation for Zigbee2MQTT.

## Table of Contents

- [Device Topics](#device-topics)
- [Bridge Topics](#bridge-topics)
- [Bridge Request/Response API](#bridge-requestresponse-api)
- [Common Payloads](#common-payloads)

## Device Topics

All device topics use the pattern: `{base_topic}/{friendly_name}/...`

Default base_topic: `zigbee2mqtt`

### State Topic

**Topic:** `zigbee2mqtt/{device}`
**Direction:** Subscribe (device → broker)

Publishes device state as JSON:

```json
{
  "state": "ON",
  "brightness": 254,
  "color_temp": 370,
  "color": {"x": 0.123, "y": 0.456},
  "linkquality": 85,
  "battery": 95,
  "temperature": 22.5,
  "humidity": 45,
  "occupancy": true,
  "contact": false,
  "last_seen": "2024-01-15T10:30:00.000Z"
}
```

### Set Topic

**Topic:** `zigbee2mqtt/{device}/set`
**Direction:** Publish (broker → device)

Control device state. Payload format varies by device type.

**Lights:**
```json
{"state": "ON"}
{"state": "OFF"}
{"state": "TOGGLE"}
{"brightness": 200}
{"brightness_percent": 80}
{"color_temp": 350}
{"color_temp_percent": 50}
{"color": {"r": 255, "g": 100, "b": 50}}
{"color": {"hex": "#FF6432"}}
{"color": {"x": 0.123, "y": 0.456}}
{"color": {"hue": 120, "saturation": 100}}
{"effect": "colorloop"}
{"transition": 2}
```

**Combined:**
```json
{
  "state": "ON",
  "brightness": 200,
  "color_temp": 350,
  "transition": 1
}
```

**Switches/Relays:**
```json
{"state": "ON"}
{"state_l1": "ON", "state_l2": "OFF"}
```

**Thermostats:**
```json
{"occupied_heating_setpoint": 21}
{"system_mode": "heat"}
{"preset": "away"}
```

**Covers:**
```json
{"state": "OPEN"}
{"state": "CLOSE"}
{"state": "STOP"}
{"position": 50}
{"tilt": 45}
```

**Locks:**
```json
{"state": "LOCK"}
{"state": "UNLOCK"}
```

### Get Topic

**Topic:** `zigbee2mqtt/{device}/get`
**Direction:** Publish (broker → device)

Request current state. Response published to state topic.

```json
{"state": ""}
{"brightness": ""}
{"color_temp": ""}
```

Request all:
```json
{"state": "", "brightness": "", "color_temp": ""}
```

### Availability Topic

**Topic:** `zigbee2mqtt/{device}/availability`
**Direction:** Subscribe

Payload: `"online"` or `"offline"`

## Bridge Topics

### Bridge State

**Topic:** `zigbee2mqtt/bridge/state`
Payload: `"online"` or `"offline"`

### Bridge Info

**Topic:** `zigbee2mqtt/bridge/info`

```json
{
  "version": "1.35.0",
  "commit": "abc1234",
  "coordinator": {
    "ieee_address": "0x00124b001234abcd",
    "type": "zStack3x0",
    "meta": {"revision": 20230507}
  },
  "network": {
    "channel": 11,
    "pan_id": 6754,
    "extended_pan_id": [0,1,2,3,4,5,6,7]
  },
  "log_level": "info",
  "permit_join": false,
  "permit_join_timeout": 0,
  "config": {...},
  "config_schema": {...},
  "restart_required": false
}
```

### Bridge Devices

**Topic:** `zigbee2mqtt/bridge/devices`

```json
[
  {
    "ieee_address": "0x00158d0001234567",
    "friendly_name": "kitchen_sensor",
    "type": "EndDevice",
    "network_address": 12345,
    "supported": true,
    "disabled": false,
    "definition": {
      "model": "RTCGQ11LM",
      "vendor": "Aqara",
      "description": "Motion sensor",
      "exposes": [...]
    },
    "power_source": "Battery",
    "date_code": "20201212",
    "software_build_id": "3.0.0_0024",
    "interviewing": false,
    "interview_completed": true
  }
]
```

### Bridge Groups

**Topic:** `zigbee2mqtt/bridge/groups`

```json
[
  {
    "id": 1,
    "friendly_name": "living_room",
    "members": [
      {"ieee_address": "0x00158d...", "endpoint": 1}
    ],
    "scenes": [
      {"id": 1, "name": "movie"}
    ]
  }
]
```

### Bridge Events

**Topic:** `zigbee2mqtt/bridge/event`

```json
{"type": "device_joined", "data": {"friendly_name": "new_device", "ieee_address": "0x..."}}
{"type": "device_leave", "data": {"friendly_name": "old_device", "ieee_address": "0x..."}}
{"type": "device_interview", "data": {"friendly_name": "device", "status": "successful"}}
{"type": "device_announce", "data": {"friendly_name": "device", "ieee_address": "0x..."}}
```

### Bridge Logging

**Topic:** `zigbee2mqtt/bridge/logging`

```json
{
  "level": "info",
  "message": "MQTT publish...",
  "namespace": "z2m"
}
```

## Bridge Request/Response API

**Pattern:**
- Request: `zigbee2mqtt/bridge/request/{command}`
- Response: `zigbee2mqtt/bridge/response/{command}`

Response format:
```json
{
  "data": {...},
  "status": "ok",
  "transaction": "optional-id"
}
```

Error response:
```json
{
  "data": {},
  "status": "error",
  "error": "Error message"
}
```

### permit_join

Enable/disable device joining:
```json
{"value": true}
{"value": true, "time": 120}
{"value": false}
```

### restart

Restart Zigbee2MQTT:
```json
{}
```

### health_check

Check bridge health:
```json
{}
```

Response: `{"data": {"healthy": true}}`

### options

Get/set runtime options:
```json
{"options": {"homeassistant": true}}
```

### device/remove

Remove device from network:
```json
{"id": "kitchen_sensor"}
{"id": "kitchen_sensor", "force": true}
{"id": "kitchen_sensor", "block": true}
```

### device/rename

Rename device:
```json
{"from": "old_name", "to": "new_name"}
```

### device/configure

Re-configure device:
```json
{"id": "kitchen_sensor"}
```

### device/options

Set device options:
```json
{
  "id": "kitchen_sensor",
  "options": {"retain": true, "qos": 1}
}
```

### device/bind

Bind devices:
```json
{
  "from": "remote_switch",
  "to": "living_room_light",
  "clusters": ["genOnOff", "genLevelCtrl"]
}
```

### device/unbind

Unbind devices:
```json
{
  "from": "remote_switch",
  "to": "living_room_light"
}
```

### device/ota_update/check

Check for firmware updates:
```json
{"id": "kitchen_sensor"}
```

### device/ota_update/update

Apply firmware update:
```json
{"id": "kitchen_sensor"}
```

### group/add

Create group:
```json
{"friendly_name": "bedroom_lights"}
{"friendly_name": "bedroom_lights", "id": 5}
```

### group/remove

Delete group:
```json
{"id": "bedroom_lights"}
```

### group/rename

Rename group:
```json
{"from": "old_group", "to": "new_group"}
```

### group/members/add

Add device to group:
```json
{"group": "bedroom_lights", "device": "bulb_1"}
{"group": "bedroom_lights", "device": "bulb_1", "endpoint": "left"}
```

### group/members/remove

Remove device from group:
```json
{"group": "bedroom_lights", "device": "bulb_1"}
```

### touchlink/factory_reset

Reset nearby Touchlink device:
```json
{}
```

### touchlink/scan

Scan for Touchlink devices:
```json
{}
```

## Common Payloads

### Light Properties

| Property | Type | Description |
|----------|------|-------------|
| state | string | ON, OFF, TOGGLE |
| brightness | number | 0-254 |
| brightness_percent | number | 0-100 |
| color_temp | number | Mireds (typically 150-500) |
| color_temp_percent | number | 0-100 |
| color | object | RGB, XY, HS, or hex |
| transition | number | Seconds |
| effect | string | Device-specific effect name |

### Sensor Properties

| Property | Type | Description |
|----------|------|-------------|
| temperature | number | Celsius |
| humidity | number | Percentage |
| pressure | number | hPa |
| illuminance | number | Lux |
| illuminance_lux | number | Lux |
| occupancy | boolean | Motion detected |
| contact | boolean | Door/window closed |
| water_leak | boolean | Water detected |
| battery | number | Percentage |
| battery_low | boolean | Low battery |
| voltage | number | mV |
| linkquality | number | 0-255 |

### Action Properties

Button/switch events:
```json
{"action": "single"}
{"action": "double"}
{"action": "hold"}
{"action": "release"}
{"action": "toggle"}
{"action": "brightness_up"}
{"action": "brightness_down"}
{"action": "arrow_left_click"}
```
