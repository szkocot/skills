# Flow Patterns

Common Node-RED automation patterns and examples.

## Table of Contents

- [Message Routing](#message-routing)
- [Data Transformation](#data-transformation)
- [Rate Limiting](#rate-limiting)
- [State Management](#state-management)
- [Error Handling](#error-handling)
- [HTTP API Patterns](#http-api-patterns)
- [MQTT Patterns](#mqtt-patterns)
- [Scheduling](#scheduling)

## Message Routing

### Switch-based Routing

Route messages based on property values:

```json
[
  {
    "id": "switch1",
    "type": "switch",
    "property": "payload.type",
    "rules": [
      {"t": "eq", "v": "temperature"},
      {"t": "eq", "v": "humidity"},
      {"t": "else"}
    ],
    "outputs": 3
  }
]
```

### Topic-based Routing

```javascript
// Function node for dynamic routing
const routes = {
  "sensors/temp": 0,
  "sensors/humidity": 1,
  "alerts": 2
};

const output = routes[msg.topic];
if (output !== undefined) {
  return [Array(3).fill(null).map((_, i) => i === output ? msg : null)];
}
return null;
```

### Parallel Processing

Split work and rejoin:

```
[Split] → [Process 1] → [Join]
       → [Process 2] →
       → [Process 3] →
```

Split node settings:
- Split on: Fixed length / String / Array
- Join mode: Automatic / Manual

## Data Transformation

### JSON Processing

```javascript
// Parse JSON string
msg.payload = JSON.parse(msg.payload);

// Extract nested data
msg.payload = msg.payload.data.results;

// Transform array
msg.payload = msg.payload.map(item => ({
  id: item.id,
  value: item.reading * 1.8 + 32  // Celsius to Fahrenheit
}));

return msg;
```

### Change Node Transformations

```json
{
  "rules": [
    {"t": "set", "p": "payload.timestamp", "pt": "msg", "to": "", "tot": "date"},
    {"t": "move", "p": "payload.temp", "pt": "msg", "to": "payload.temperature", "tot": "msg"},
    {"t": "delete", "p": "payload.raw", "pt": "msg"},
    {"t": "set", "p": "payload.unit", "pt": "msg", "to": "celsius", "tot": "str"}
  ]
}
```

### Aggregation

Collect messages and aggregate:

```javascript
// Initialize on first message
let data = flow.get("buffer") || [];

// Add to buffer
data.push(msg.payload);

// Check if complete
if (data.length >= 10) {
  const avg = data.reduce((a, b) => a + b, 0) / data.length;
  flow.set("buffer", []);
  msg.payload = { average: avg, count: data.length };
  return msg;
}

flow.set("buffer", data);
return null;  // Don't send yet
```

## Rate Limiting

### Delay Node

- **Fixed delay**: Wait N seconds
- **Rate limit**: Max N messages per time period
- **Drop intermediate**: Only pass latest

### Debounce Pattern

Only process after activity stops:

```javascript
// Function node with context
const DEBOUNCE_MS = 1000;
const timerId = context.get("timer");

if (timerId) {
  clearTimeout(timerId);
}

const newTimer = setTimeout(() => {
  node.send(msg);
  context.set("timer", null);
}, DEBOUNCE_MS);

context.set("timer", newTimer);
return null;
```

### Throttle Pattern

Limit to one message per interval:

```javascript
const THROTTLE_MS = 5000;
const lastSent = context.get("lastSent") || 0;
const now = Date.now();

if (now - lastSent >= THROTTLE_MS) {
  context.set("lastSent", now);
  return msg;
}
return null;
```

## State Management

### State Machine

```javascript
const states = {
  idle: { start: "running", reset: "idle" },
  running: { stop: "stopped", error: "error" },
  stopped: { start: "running", reset: "idle" },
  error: { reset: "idle" }
};

const currentState = flow.get("state") || "idle";
const action = msg.payload.action;

const nextState = states[currentState]?.[action];
if (nextState) {
  flow.set("state", nextState);
  msg.payload = { previous: currentState, current: nextState };
  return msg;
}

node.warn(`Invalid transition: ${currentState} + ${action}`);
return null;
```

### Persistent Context

Configure in settings.js:

```javascript
contextStorage: {
  default: { module: "memory" },
  file: { module: "localfilesystem" }
}
```

Use persistent storage:

```javascript
// Store persistently
flow.set("config", data, "file");

// Retrieve
const config = flow.get("config", "file");
```

## Error Handling

### Catch-all Pattern

```
[Any Nodes] → (error) → [Catch] → [Log Error] → [Notify]
```

Catch node configuration:
- Catch errors from: All nodes / Selected nodes
- Include: node.error() / node.error(msg)

### Retry Pattern

```javascript
const MAX_RETRIES = 3;
const retries = msg._retries || 0;

try {
  // Attempt operation
  msg.payload = await riskyOperation(msg.payload);
  return [msg, null];  // Success output
} catch (err) {
  if (retries < MAX_RETRIES) {
    msg._retries = retries + 1;
    msg._error = err.message;
    return [null, msg];  // Retry output (wire back)
  }
  node.error("Max retries exceeded", msg);
  return null;
}
```

### Circuit Breaker

```javascript
const THRESHOLD = 5;
const TIMEOUT = 60000;

let failures = flow.get("failures") || 0;
let circuitOpen = flow.get("circuitOpen") || false;
let openTime = flow.get("openTime") || 0;

// Check if circuit should close
if (circuitOpen && Date.now() - openTime > TIMEOUT) {
  circuitOpen = false;
  failures = 0;
}

if (circuitOpen) {
  node.warn("Circuit open - request blocked");
  return null;
}

try {
  msg.payload = await operation();
  failures = 0;
  flow.set("failures", failures);
  return msg;
} catch (err) {
  failures++;
  if (failures >= THRESHOLD) {
    circuitOpen = true;
    flow.set("circuitOpen", true);
    flow.set("openTime", Date.now());
  }
  flow.set("failures", failures);
  throw err;
}
```

## HTTP API Patterns

### REST Endpoint

```
[HTTP In GET /api/items] → [Function: Get Items] → [HTTP Response]
[HTTP In POST /api/items] → [Function: Create Item] → [HTTP Response]
[HTTP In GET /api/items/:id] → [Function: Get Item] → [HTTP Response]
```

Function for GET /api/items:

```javascript
const items = global.get("items") || [];
msg.payload = items;
msg.headers = { "Content-Type": "application/json" };
return msg;
```

Function for POST /api/items:

```javascript
const items = global.get("items") || [];
const newItem = {
  id: Date.now(),
  ...msg.payload
};
items.push(newItem);
global.set("items", items);

msg.payload = newItem;
msg.statusCode = 201;
return msg;
```

### Webhook Handler

```
[HTTP In POST /webhook] → [Validate] → [Process] → [HTTP Response]
                                    ↓
                              [Queue for later]
```

Validation function:

```javascript
const secret = env.get("WEBHOOK_SECRET");
const signature = msg.req.headers["x-signature"];

if (!verifySignature(msg.payload, signature, secret)) {
  msg.statusCode = 401;
  msg.payload = { error: "Invalid signature" };
  return [null, msg];  // Error output
}
return [msg, null];  // Success output
```

## MQTT Patterns

### Request/Response

```
[Inject] → [Set Topic] → [MQTT Out: request/topic]

[MQTT In: response/+] → [Process Response]
```

With correlation:

```javascript
// Request
msg.correlationId = RED.util.generateId();
msg.topic = `request/${msg.correlationId}`;
flow.set(`pending_${msg.correlationId}`, { timestamp: Date.now() });
return msg;

// Response handler
const pending = flow.get(`pending_${msg.correlationId}`);
if (pending) {
  flow.set(`pending_${msg.correlationId}`, null);
  msg.roundTrip = Date.now() - pending.timestamp;
  return msg;
}
```

### Fan-out/Fan-in

Publish to multiple topics, collect responses:

```javascript
// Fan-out
const devices = ["device1", "device2", "device3"];
const requestId = RED.util.generateId();

flow.set(`request_${requestId}`, {
  expected: devices.length,
  received: [],
  timestamp: Date.now()
});

const messages = devices.map(d => ({
  topic: `command/${d}`,
  payload: { requestId, command: msg.payload }
}));

return [messages];
```

## Scheduling

### Cron-based

Inject node with cron expression:

```
0 0 * * *    - Daily at midnight
0 */6 * * *  - Every 6 hours
0 9 * * 1-5  - Weekdays at 9am
*/5 * * * *  - Every 5 minutes
```

### Time-window Pattern

Only process during certain hours:

```javascript
const hour = new Date().getHours();
const START_HOUR = 9;
const END_HOUR = 17;

if (hour >= START_HOUR && hour < END_HOUR) {
  return msg;
}

// Outside hours - queue or drop
node.warn("Outside operating hours");
return null;
```

### Sunrise/Sunset

Using node-red-contrib-sun-position:

```
[Sun Position] → [Switch: altitude > 0] → [Daytime flow]
                                       → [Nighttime flow]
```
