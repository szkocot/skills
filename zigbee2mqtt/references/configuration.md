# Configuration Reference

Complete configuration options for `data/configuration.yaml`.

## Table of Contents

- [MQTT](#mqtt)
- [Serial/Adapter](#serialadapter)
- [Advanced/Network](#advancednetwork)
- [Frontend](#frontend)
- [Availability](#availability)
- [OTA Updates](#ota-updates)
- [Home Assistant](#home-assistant)
- [Device Options](#device-options)
- [Group Options](#group-options)

## MQTT

```yaml
mqtt:
  server: mqtt://localhost:1883      # Required: MQTT broker URL
  base_topic: zigbee2mqtt            # Base topic (default: zigbee2mqtt)
  user: username                     # Auth username
  password: password                 # Auth password
  client_id: zigbee2mqtt             # MQTT client ID
  keepalive: 60                      # Keepalive interval (seconds)
  version: 4                         # MQTT protocol version (4 or 5)

  # TLS/SSL
  ca: /path/to/ca.crt
  cert: /path/to/client.crt
  key: /path/to/client.key
  reject_unauthorized: true

  # Message options
  include_device_information: false  # Include device info in messages
  force_disable_retain: false        # Disable retain flag globally
```

## Serial/Adapter

```yaml
serial:
  port: /dev/ttyUSB0           # Serial port path
  # port: tcp://192.168.1.10:6638  # TCP for remote adapters
  baudrate: 115200             # Baud rate
  rtscts: false                # Hardware flow control
  adapter: zstack              # Adapter type: zstack, deconz, zigate, ezsp, ember, zboss
  disable_led: false           # Disable adapter LED
```

**Adapter types:**
- `zstack` - Texas Instruments CC253x, CC26x2, CC1352
- `deconz` - Dresden Elektronik ConBee/RaspBee
- `ezsp` - Silicon Labs EZSP (older)
- `ember` - Silicon Labs EmberZNet (newer)
- `zigate` - ZiGate
- `zboss` - Nordic nRF52

## Advanced/Network

```yaml
advanced:
  # Logging
  log_level: info               # debug, info, warning, error
  log_output:
    - console
    - file
  log_directory: data/log
  log_file: log.txt
  log_rotation: true
  log_symlink_current: false
  log_namespaced_levels:        # Per-namespace log levels
    z2m:mqtt: warning
    zh:zstack: debug

  # Network
  pan_id: GENERATE              # 0x0000-0xFFFE or GENERATE
  ext_pan_id: GENERATE          # 8-byte array or GENERATE
  channel: 11                   # 11-26
  network_key: GENERATE         # 16-byte array or GENERATE

  # Behavior
  last_seen: disable            # disable, ISO_8601, ISO_8601_local, epoch
  elapsed: false                # Include elapsed time since last_seen
  cache_state: true             # Cache device state
  cache_state_persistent: true  # Persist cache across restarts
  cache_state_send_on_startup: true

  # Adapter settings
  adapter_concurrent: null      # Concurrent adapter requests
  adapter_delay: null           # Delay between adapter requests (ms)
  transmit_power: null          # Transmit power (adapter-dependent)

  # Device management
  ikea_ota_use_test_url: false
  legacy_api: false             # Enable legacy MQTT API
  legacy_availability_payload: false

  # Output format
  output: json                  # json, attribute, attribute_and_json
```

## Frontend

```yaml
frontend:
  enabled: true                 # Enable web UI
  port: 8080                    # Web UI port
  host: 0.0.0.0                 # Bind address
  url: null                     # External URL for links
  auth_token: null              # Optional auth token
  ssl_cert: null                # Path to SSL certificate
  ssl_key: null                 # Path to SSL key
```

## Availability

```yaml
availability:
  active:
    timeout: 10                 # Minutes before device marked offline
  passive:
    timeout: 1500               # Minutes for passive devices (sensors)
```

Or simple boolean:
```yaml
availability: true              # Enable with defaults
```

## OTA Updates

```yaml
ota:
  update_check_interval: 1440   # Check interval (minutes), 0 to disable
  disable_automatic_update_check: false
  zigbee_ota_override_index_location: null  # Custom OTA index URL
```

## Home Assistant

```yaml
homeassistant: true             # Enable HA MQTT discovery

# Or with options:
homeassistant:
  discovery_topic: homeassistant  # HA discovery topic
  status_topic: homeassistant/status
  legacy_entity_attributes: true
  legacy_triggers: true
```

## Device Options

In `devices.yaml` or under `devices:` in main config:

```yaml
'0x00158d0001234567':           # IEEE address
  friendly_name: kitchen_sensor # Required: friendly name
  retain: false                 # MQTT retain flag
  qos: 0                        # MQTT QoS (0, 1, 2)
  disabled: false               # Disable device
  retention: null               # State retention time (seconds)
  debounce: null                # Debounce time (seconds)
  debounce_ignore:              # Attributes to ignore in debounce
    - action
  filtered_attributes: []       # Don't publish these attributes
  filtered_cache: []            # Don't cache these attributes
  filtered_optimistic: []       # Don't apply optimistic updates
  optimistic: true              # Enable optimistic updates

  # Home Assistant overrides
  homeassistant:
    temperature:
      expire_after: 300
    occupancy:
      device_class: motion
```

## Group Options

In `groups.yaml` or under `groups:` in main config:

```yaml
'1':                            # Group ID (numeric string)
  friendly_name: living_room    # Required: group name
  retain: false
  qos: 0
  devices:                      # Devices in group
    - kitchen_bulb
    - living_room_bulb/left     # Specific endpoint
  scenes:                       # Scene definitions
    - name: movie
      state:
        state: 'ON'
        brightness: 50
    - name: bright
      state:
        state: 'ON'
        brightness: 254
```

## Environment Variables

Override any config with `ZIGBEE2MQTT_CONFIG_*`:

```bash
ZIGBEE2MQTT_CONFIG_MQTT_SERVER=mqtt://broker:1883
ZIGBEE2MQTT_CONFIG_SERIAL_PORT=/dev/ttyACM0
ZIGBEE2MQTT_CONFIG_ADVANCED_CHANNEL=15
```

Nested keys use underscores. Arrays use comma separation.
