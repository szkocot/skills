# Home Assistant Integration

Detailed guide for integrating Node-RED with Home Assistant using `node-red-contrib-home-assistant-websocket`.

## Table of Contents

- [Setup](#setup)
- [Node Reference](#node-reference)
- [Common Patterns](#common-patterns)
- [Entity Attributes](#entity-attributes)
- [Service Calls](#service-calls)
- [Automation Examples](#automation-examples)

## Setup

### Installation

```bash
cd ~/.node-red
npm install node-red-contrib-home-assistant-websocket
```

Or via Node-RED: Menu → Manage palette → Install → search "home-assistant-websocket"

### Configuration Node

Create a Home Assistant server config:

1. **Base URL**: `http://homeassistant.local:8123` or `http://IP:8123`
2. **Access Token**: Long-lived access token from HA
   - HA Profile → Long-Lived Access Tokens → Create Token
3. **Enable global context**: Optional, exposes `homeassistant.homeAssistant.states`

### Connection Settings

```
Base URL: http://192.168.1.100:8123
Access Token: eyJ0eXAiOi...
Cache Autocomplete: Yes (recommended)
Enable Global Context Store: Optional
```

## Node Reference

### Events: all

Listen to all Home Assistant events:

```
Event Type: state_changed (or leave blank for all)
Output: Event data object
```

Output message:
```javascript
{
  event_type: "state_changed",
  payload: {
    entity_id: "light.living_room",
    new_state: { state: "on", attributes: {...} },
    old_state: { state: "off", attributes: {...} }
  }
}
```

### Events: state

Monitor specific entity state changes:

```
Entity: sensor.temperature
If State: (optional) Specific state to trigger on
Output properties: Choose what to include
```

Output message:
```javascript
{
  payload: "22.5",           // Entity state
  data: {
    entity_id: "sensor.temperature",
    new_state: { state: "22.5", attributes: {...} },
    old_state: { state: "22.0", attributes: {...} }
  }
}
```

### Current State

Get current state of an entity:

```
Entity ID: light.kitchen
State Type: String/Number/Boolean
```

Output message:
```javascript
{
  payload: "on",
  data: {
    entity_id: "light.kitchen",
    state: "on",
    attributes: {
      brightness: 255,
      color_temp: 370,
      friendly_name: "Kitchen Light"
    },
    last_changed: "2024-01-15T10:30:00Z",
    last_updated: "2024-01-15T10:30:00Z"
  }
}
```

### Call Service

Execute Home Assistant services:

```
Domain: light
Service: turn_on
Entity ID: light.living_room (or from msg.payload.entity_id)
Data: {"brightness": 255}
```

Common service examples:

| Domain | Service | Data |
|--------|---------|------|
| light | turn_on | `{"brightness": 255, "color_temp": 350}` |
| light | turn_off | `{}` |
| switch | toggle | `{}` |
| climate | set_temperature | `{"temperature": 22}` |
| cover | set_cover_position | `{"position": 50}` |
| media_player | play_media | `{"media_content_id": "...", "media_content_type": "music"}` |
| notify | mobile_app_phone | `{"message": "Hello", "title": "Alert"}` |
| script | my_script | `{}` |
| scene | turn_on | `{}` |
| automation | trigger | `{}` |

### Get Entities

Query multiple entities:

```
Search Type: Substring/Regex/List
Search: "light" or ["light.a", "light.b"]
```

Output: Array of entity objects

### Fire Event

Trigger custom events in Home Assistant:

```
Event: custom_event_name
Data: {"key": "value"}
```

### Get History

Retrieve entity history:

```
Entity ID: sensor.temperature
Start Date: JSONata expression or timestamp
End Date: JSONata expression or timestamp
```

### Render Template

Process Jinja2 templates:

```
Template: {{ states('sensor.temperature') }}°C
```

### Webhook

Trigger flows from HA automations:

```
Webhook ID: my_webhook
Allowed Methods: POST
```

Call from HA automation:
```yaml
action:
  - service: rest_command.trigger_nodered
    data:
      webhook_id: my_webhook
      payload: "{{ trigger.entity_id }}"
```

## Common Patterns

### Motion-activated Light

```
[Events: state (motion sensor)]
    → [Switch: payload == "on"]
    → [Call Service: light.turn_on]

[Events: state (motion sensor)]
    → [Switch: payload == "off"]
    → [Delay: 5 min]
    → [Call Service: light.turn_off]
```

### Temperature-based Control

```
[Events: state (temp sensor)]
    → [Function: Check threshold]
    → [Switch: action]
        → [Call Service: climate.set_hvac_mode heat]
        → [Call Service: climate.set_hvac_mode cool]
        → [Call Service: climate.set_hvac_mode off]
```

Function:
```javascript
const temp = parseFloat(msg.payload);
const TARGET = 22;
const TOLERANCE = 1;

if (temp < TARGET - TOLERANCE) {
  msg.action = "heat";
} else if (temp > TARGET + TOLERANCE) {
  msg.action = "cool";
} else {
  msg.action = "off";
}
return msg;
```

### Presence-based Automation

```
[Events: state (person.john)]
    → [Switch]
        → [payload == "home"] → [Scene: home]
        → [payload == "not_home"] → [Scene: away]
```

### Multi-condition Check

```javascript
// Function node checking multiple states
const states = global.get("homeassistant.homeAssistant.states");

const isHome = states["person.john"].state === "home";
const isDark = parseFloat(states["sensor.illuminance"].state) < 100;
const isEvening = new Date().getHours() >= 18;

if (isHome && isDark && isEvening) {
  return { payload: { entity_id: "light.living_room" } };
}
return null;
```

### Notification with Conditions

```
[Trigger]
    → [Current State: input_boolean.notifications]
    → [Switch: payload == "on"]
    → [Call Service: notify.mobile_app]
```

## Entity Attributes

Access entity attributes in function nodes:

```javascript
// From state change event
const brightness = msg.data.new_state.attributes.brightness;
const friendly_name = msg.data.new_state.attributes.friendly_name;

// From global context (if enabled)
const states = global.get("homeassistant.homeAssistant.states");
const attrs = states["light.kitchen"].attributes;
```

Common attributes by domain:

**Light:**
- `brightness` (0-255)
- `color_temp` (mireds)
- `rgb_color` [r, g, b]
- `effect`
- `supported_features`

**Climate:**
- `temperature`
- `current_temperature`
- `hvac_action`
- `preset_mode`

**Sensor:**
- `unit_of_measurement`
- `device_class`
- `state_class`

**Cover:**
- `current_position`
- `current_tilt_position`

## Service Calls

### Dynamic Service Data

```javascript
// Function node before Call Service
msg.payload = {
  domain: "light",
  service: "turn_on",
  data: {
    entity_id: "light.living_room",
    brightness: Math.round(msg.payload.level * 2.55),
    transition: 2
  }
};
return msg;
```

### Service with Multiple Entities

```javascript
msg.payload = {
  data: {
    entity_id: ["light.kitchen", "light.dining", "light.living_room"],
    brightness: 200
  }
};
return msg;
```

### Conditional Service

```javascript
const hour = new Date().getHours();
const brightness = hour < 8 || hour > 20 ? 100 : 255;

msg.payload = {
  data: {
    entity_id: msg.entity_id,
    brightness: brightness
  }
};
return msg;
```

## Automation Examples

### Adaptive Lighting

```javascript
// Calculate color temp based on time
const hour = new Date().getHours();
let colorTemp;

if (hour < 6 || hour > 21) {
  colorTemp = 500;  // Warm
} else if (hour > 8 && hour < 18) {
  colorTemp = 250;  // Cool
} else {
  // Transition
  const progress = hour < 12
    ? (hour - 6) / 2
    : (21 - hour) / 3;
  colorTemp = 500 - (progress * 250);
}

msg.payload = {
  data: {
    entity_id: "light.living_room",
    color_temp: Math.round(colorTemp)
  }
};
return msg;
```

### Door Open Alert

```
[Events: state (binary_sensor.front_door)]
    → [Switch: payload == "on"]
    → [Delay: 5 min]
    → [Current State: binary_sensor.front_door]
    → [Switch: payload == "on"]
    → [Call Service: notify.mobile_app]
        Data: {"message": "Front door has been open for 5 minutes"}
```

### Energy Monitoring

```javascript
// Track daily energy usage
const energy = parseFloat(msg.payload);
const today = new Date().toDateString();
let daily = flow.get("daily_energy") || { date: today, total: 0 };

if (daily.date !== today) {
  // New day - store yesterday and reset
  const yesterday = daily;
  daily = { date: today, total: 0 };

  // Send daily report
  node.send([null, {
    payload: {
      date: yesterday.date,
      total_kwh: yesterday.total
    }
  }]);
}

daily.total = energy;
flow.set("daily_energy", daily);

msg.payload = daily;
return [msg, null];
```

### Vacation Mode

```
[Events: state (input_boolean.vacation_mode)]
    → [Switch: payload == "on"]
    → [Random Delay: 15-45 min]
    → [Call Service: light.toggle]
        Entity: Random from list
    → [Link: loop back to delay]
```

Function for random light:
```javascript
const lights = [
  "light.living_room",
  "light.bedroom",
  "light.kitchen"
];
const random = lights[Math.floor(Math.random() * lights.length)];
msg.payload = { data: { entity_id: random } };
return msg;
```
