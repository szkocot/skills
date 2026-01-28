# Device Converter Patterns

Reference for creating device definitions in zigbee-herdsman-converters.

## Table of Contents

- [Definition Structure](#definition-structure)
- [Modern Extend Pattern](#modern-extend-pattern)
- [Custom Converters](#custom-converters)
- [Expose Definitions](#expose-definitions)
- [Tuya Devices](#tuya-devices)
- [External Converters](#external-converters)

## Definition Structure

Basic device definition:

```typescript
import {deviceEndpoints, light, onOff} from '../lib/modernExtend';
import * as exposes from '../lib/exposes';
import * as fz from '../converters/fromZigbee';
import * as tz from '../converters/toZigbee';

const e = exposes.presets;

const definitions: DefinitionWithExtend[] = [
    {
        zigbeeModel: ['lumi.sensor_motion.aq2'],  // From device interview
        model: 'RTCGQ11LM',                       // User-facing model
        vendor: 'Aqara',
        description: 'Motion sensor',
        fromZigbee: [fz.occupancy, fz.battery, fz.illuminance],
        toZigbee: [],
        exposes: [e.occupancy(), e.battery(), e.illuminance()],
    },
];

export default definitions;
```

## Modern Extend Pattern

Preferred approach for common device types. Reduces boilerplate.

### Lights

```typescript
import {light} from '../lib/modernExtend';

// On/off only
{
    extend: [light()],
}

// With brightness
{
    extend: [light({brightness: true})],
}

// With color temperature
{
    extend: [light({colorTemp: {range: [153, 500]}})],
}

// Full color
{
    extend: [light({color: true})],
}

// Color + color temp
{
    extend: [light({color: {modes: ['xy', 'hs']}, colorTemp: {range: [153, 500]}})],
}

// With transition support
{
    extend: [light({brightness: true, powerOnBehavior: true, levelConfig: true})],
}
```

### Switches/Relays

```typescript
import {onOff, deviceEndpoints} from '../lib/modernExtend';

// Single switch
{
    extend: [onOff()],
}

// Multi-endpoint (2 relays)
{
    extend: [
        deviceEndpoints({endpoints: {l1: 1, l2: 2}}),
        onOff({endpointNames: ['l1', 'l2']}),
    ],
}

// With power monitoring
{
    extend: [onOff({powerOnBehavior: true})],
    fromZigbee: [fz.electrical_measurement, fz.metering],
    exposes: [e.power(), e.energy()],
}
```

### Sensors

```typescript
import {temperature, humidity, battery, iasZoneAlarm} from '../lib/modernExtend';

// Temperature/humidity sensor
{
    extend: [temperature(), humidity(), battery()],
}

// Motion sensor
{
    extend: [iasZoneAlarm({zoneType: 'occupancy', zoneAttributes: ['alarm_1', 'tamper']}), battery()],
}

// Contact sensor
{
    extend: [iasZoneAlarm({zoneType: 'contact', zoneAttributes: ['alarm_1', 'battery_low']}), battery()],
}
```

### Covers

```typescript
import {windowCovering} from '../lib/modernExtend';

{
    extend: [windowCovering({controls: ['lift', 'tilt']})],
}
```

## Custom Converters

When modernExtend doesn't cover your needs.

### fromZigbee (device → MQTT)

```typescript
const fzLocal = {
    custom_occupancy: {
        cluster: 'msOccupancySensing',
        type: ['attributeReport', 'readResponse'],
        convert: (model, msg, publish, options, meta) => {
            const occupancy = msg.data.occupancy === 1;
            return {occupancy};
        },
    },

    custom_multistate: {
        cluster: 'genMultistateInput',
        type: ['attributeReport', 'readResponse'],
        convert: (model, msg, publish, options, meta) => {
            const lookup = {0: 'hold', 1: 'single', 2: 'double', 3: 'triple'};
            const action = lookup[msg.data.presentValue];
            return action ? {action} : undefined;
        },
    },
};
```

### toZigbee (MQTT → device)

```typescript
const tzLocal = {
    custom_brightness: {
        key: ['brightness'],
        convertSet: async (entity, key, value, meta) => {
            await entity.command('genLevelCtrl', 'moveToLevel', {
                level: value,
                transtime: 0,
            });
            return {state: {brightness: value}};
        },
        convertGet: async (entity, key, meta) => {
            await entity.read('genLevelCtrl', ['currentLevel']);
        },
    },
};
```

## Expose Definitions

Define what the device exposes to MQTT/Home Assistant.

### Presets

```typescript
import * as exposes from '../lib/exposes';
const e = exposes.presets;

// Common presets
e.battery()
e.temperature()
e.humidity()
e.pressure()
e.illuminance()
e.illuminance_lux()
e.occupancy()
e.contact()
e.water_leak()
e.smoke()
e.carbon_monoxide()
e.vibration()
e.action(['single', 'double', 'hold'])
e.power()
e.energy()
e.voltage()
e.current()
e.linkquality()
```

### Custom Exposes

```typescript
import * as exposes from '../lib/exposes';
const ea = exposes.access;

// Numeric
exposes.numeric('soil_moisture', ea.STATE)
    .withUnit('%')
    .withDescription('Soil moisture')
    .withValueMin(0)
    .withValueMax(100)

// Binary
exposes.binary('child_lock', ea.STATE_SET, 'ON', 'OFF')
    .withDescription('Child lock')

// Enum
exposes.enum('mode', ea.STATE_SET, ['auto', 'manual', 'off'])
    .withDescription('Operating mode')

// Composite
exposes.composite('color', ea.STATE_SET)
    .withFeature(exposes.numeric('x', ea.STATE_SET).withValueMin(0).withValueMax(1))
    .withFeature(exposes.numeric('y', ea.STATE_SET).withValueMin(0).withValueMax(1))
```

### Access Flags

```typescript
const ea = exposes.access;
ea.STATE        // Read-only (0b001)
ea.SET          // Write-only (0b010)
ea.STATE_SET    // Read/Write (0b011)
ea.STATE_GET    // Read + explicit get (0b101)
ea.ALL          // Read/Write + explicit get (0b111)
```

## Tuya Devices

Tuya devices use proprietary datapoints instead of standard Zigbee clusters.

### Tuya Datapoint Converters

```typescript
import {tuya} from '../lib/modernExtend';
import * as tuya from '../lib/tuya';

{
    fingerprint: tuya.fingerprint('TS0601', ['_TZE200_example']),
    model: 'TS0601_example',
    vendor: 'Tuya',
    description: 'Example Tuya device',
    fromZigbee: [tuya.fz.datapoints],
    toZigbee: [tuya.tz.datapoints],
    configure: tuya.configureMagicPacket,
    exposes: [
        e.switch(),
        e.temperature(),
    ],
    meta: {
        tuyaDatapoints: [
            [1, 'state', tuya.valueConverter.onOff],
            [2, 'temperature', tuya.valueConverter.divideBy10],
            [3, 'humidity', tuya.valueConverter.raw],
            [4, 'mode', tuya.valueConverterBasic.lookup({
                'auto': tuya.enum(0),
                'manual': tuya.enum(1),
            })],
        ],
    },
}
```

### Common Tuya Value Converters

```typescript
tuya.valueConverter.onOff           // Boolean on/off
tuya.valueConverter.raw             // Pass through unchanged
tuya.valueConverter.divideBy10      // Divide by 10
tuya.valueConverter.divideBy100     // Divide by 100
tuya.valueConverter.temperature     // Temperature with offset
tuya.valueConverter.batteryState    // Battery percentage
```

## External Converters

For local testing without modifying source. Create `data/external_converters/my_device.js`:

### Simple Device

```javascript
const {onOff} = require('zigbee-herdsman-converters/lib/modernExtend');

const definition = {
    zigbeeModel: ['TS0001'],
    model: 'TS0001_custom',
    vendor: 'TuYa',
    description: 'Custom switch',
    extend: [onOff()],
};

module.exports = definition;
```

### With Custom Converter

```javascript
const fz = require('zigbee-herdsman-converters/converters/fromZigbee');
const tz = require('zigbee-herdsman-converters/converters/toZigbee');
const exposes = require('zigbee-herdsman-converters/lib/exposes');
const e = exposes.presets;

const fzLocal = {
    custom_attr: {
        cluster: 'genBasic',
        type: ['attributeReport'],
        convert: (model, msg, publish, options, meta) => {
            if (msg.data.hasOwnProperty('modelId')) {
                return {custom: msg.data.modelId};
            }
        },
    },
};

const definition = {
    zigbeeModel: ['CustomModel'],
    model: 'CUSTOM-001',
    vendor: 'CustomVendor',
    description: 'Custom device',
    fromZigbee: [fz.on_off, fzLocal.custom_attr],
    toZigbee: [tz.on_off],
    exposes: [
        e.switch(),
        exposes.text('custom', exposes.access.STATE).withDescription('Custom attribute'),
    ],
};

module.exports = definition;
```

### Enable External Converter

In `configuration.yaml`:

```yaml
external_converters:
  - my_device.js
```

Or load via MQTT:

```json
// Topic: zigbee2mqtt/bridge/request/converter/save
{
  "name": "my_device.js",
  "code": "const definition = {...}; module.exports = definition;"
}
```

## Finding Device Information

1. **Pair the device** with Zigbee2MQTT
2. **Check logs** for interview data:
   ```
   Device '0x00158d...' joined
   Interview started for '0x00158d...'
   modelId: 'lumi.sensor_motion.aq2'
   Clusters: genBasic, genPowerCfg, msOccupancySensing...
   ```
3. **Identify clusters** and their attributes
4. **Map to converters** based on cluster functionality

Common cluster mappings:
- `genOnOff` → on/off switch
- `genLevelCtrl` → brightness/level
- `lightingColorCtrl` → color/color_temp
- `msTemperatureMeasurement` → temperature
- `msRelativeHumidity` → humidity
- `msOccupancySensing` → occupancy
- `ssIasZone` → contact/motion/water_leak
- `haElectricalMeasurement` → power/voltage/current
- `seMetering` → energy consumption
