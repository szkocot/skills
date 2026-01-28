# Custom Node Development

Complete guide for creating Node-RED custom nodes.

## Table of Contents

- [Package Structure](#package-structure)
- [JavaScript Implementation](#javascript-implementation)
- [HTML Definition](#html-definition)
- [Configuration Nodes](#configuration-nodes)
- [Credentials](#credentials)
- [Testing](#testing)

## Package Structure

```
node-red-contrib-mynode/
├── package.json
├── mynode.js           # Node implementation
└── mynode.html         # Editor UI and help
```

### package.json

```json
{
  "name": "node-red-contrib-mynode",
  "version": "1.0.0",
  "description": "Custom node for Node-RED",
  "keywords": ["node-red"],
  "node-red": {
    "nodes": {
      "mynode": "mynode.js"
    }
  },
  "dependencies": {},
  "devDependencies": {
    "node-red-node-test-helper": "^0.3.0"
  }
}
```

Naming conventions:
- `node-red-contrib-*` for community nodes
- `node-red-node-*` for official nodes

## JavaScript Implementation

### Basic Node

```javascript
module.exports = function(RED) {
  function MyNode(config) {
    RED.nodes.createNode(this, config);
    const node = this;

    // Store config properties
    node.property = config.property;

    // Handle input messages
    node.on('input', function(msg, send, done) {
      // Process message
      msg.payload = processData(msg.payload);

      // Send output (use send function for Node-RED 1.0+)
      send(msg);

      // Signal completion
      if (done) done();
    });

    // Cleanup on close
    node.on('close', function(done) {
      // Cleanup resources
      done();
    });
  }

  RED.nodes.registerType("mynode", MyNode);
};
```

### Multiple Outputs

```javascript
node.on('input', function(msg, send, done) {
  const msg1 = { payload: "output 1" };
  const msg2 = { payload: "output 2" };

  // Send to specific outputs [output1, output2]
  send([msg1, msg2]);

  // Send to first output only
  send([msg1, null]);

  // Send multiple messages to one output
  send([[msg1, msg2], null]);

  done();
});
```

### Status Indicators

```javascript
// Show status
node.status({
  fill: "green",    // green, yellow, red, grey, blue
  shape: "dot",     // dot (filled), ring (outline)
  text: "connected"
});

// Clear status
node.status({});
```

### Error Handling

```javascript
node.on('input', function(msg, send, done) {
  try {
    // Process
    msg.payload = riskyOperation(msg.payload);
    send(msg);
    done();
  } catch (err) {
    // Report error (triggers Catch node)
    done(err);
    // Or: node.error(err, msg);
  }
});
```

### Async Operations

```javascript
node.on('input', async function(msg, send, done) {
  try {
    const result = await asyncOperation();
    msg.payload = result;
    send(msg);
    done();
  } catch (err) {
    done(err);
  }
});
```

### Context Access

```javascript
// Node context (per node instance)
const nodeContext = node.context();
nodeContext.set("key", value);
const val = nodeContext.get("key");

// Flow context (shared in flow)
const flowContext = node.context().flow;
flowContext.set("key", value);

// Global context (shared everywhere)
const globalContext = node.context().global;
globalContext.set("key", value);

// Async context operations
await nodeContext.set("key", value);
const val = await nodeContext.get("key");
```

### Using Config Nodes

```javascript
function MyNode(config) {
  RED.nodes.createNode(this, config);

  // Get reference to config node
  this.server = RED.nodes.getNode(config.server);

  if (this.server) {
    // Use config node properties
    const host = this.server.host;
    const token = this.server.credentials.token;
  }
}
```

## HTML Definition

### Node Registration

```html
<script type="text/javascript">
  RED.nodes.registerType('mynode', {
    category: 'function',           // Palette category
    color: '#a6bbcf',               // Node color
    defaults: {                     // Editable properties
      name: { value: "" },
      property: { value: "payload", required: true },
      operation: { value: "default" }
    },
    inputs: 1,                      // Number of inputs (0 or 1)
    outputs: 1,                     // Number of outputs
    icon: "font-awesome/fa-cog",    // Node icon
    label: function() {             // Display label
      return this.name || "my node";
    },
    paletteLabel: "my node",        // Palette label
    labelStyle: function() {        // Label styling
      return this.name ? "node_label_italic" : "";
    },
    inputLabels: "input",           // Input port label
    outputLabels: ["output"],       // Output port labels
    oneditprepare: function() {     // Called when edit dialog opens
      // Initialize UI elements
    },
    oneditsave: function() {        // Called when saving
      // Validate/transform before save
    },
    oneditcancel: function() {      // Called on cancel
      // Cleanup
    }
  });
</script>
```

### Edit Dialog Template

```html
<script type="text/html" data-template-name="mynode">
  <div class="form-row">
    <label for="node-input-name">
      <i class="fa fa-tag"></i> Name
    </label>
    <input type="text" id="node-input-name" placeholder="Name">
  </div>

  <div class="form-row">
    <label for="node-input-property">
      <i class="fa fa-ellipsis-h"></i> Property
    </label>
    <input type="text" id="node-input-property">
  </div>

  <div class="form-row">
    <label for="node-input-operation">
      <i class="fa fa-wrench"></i> Operation
    </label>
    <select id="node-input-operation">
      <option value="option1">Option 1</option>
      <option value="option2">Option 2</option>
    </select>
  </div>
</script>
```

### Help Documentation

```html
<script type="text/html" data-help-name="mynode">
  <p>Brief description of what this node does.</p>

  <h3>Inputs</h3>
  <dl class="message-properties">
    <dt>payload <span class="property-type">string | buffer</span></dt>
    <dd>Description of expected input</dd>
    <dt class="optional">topic <span class="property-type">string</span></dt>
    <dd>Optional topic description</dd>
  </dl>

  <h3>Outputs</h3>
  <dl class="message-properties">
    <dt>payload <span class="property-type">object</span></dt>
    <dd>Description of output</dd>
  </dl>

  <h3>Details</h3>
  <p>Detailed explanation of node behavior.</p>

  <h3>References</h3>
  <ul>
    <li><a href="https://example.com">External docs</a></li>
  </ul>
</script>
```

### TypedInput Widget

For property inputs that support multiple types:

```html
<div class="form-row">
  <label for="node-input-payload">Payload</label>
  <input type="text" id="node-input-payload">
  <input type="hidden" id="node-input-payloadType">
</div>

<script>
  oneditprepare: function() {
    $("#node-input-payload").typedInput({
      type: "msg",
      types: ["msg", "flow", "global", "str", "num", "bool", "json"],
      typeField: "#node-input-payloadType"
    });
  }
</script>
```

## Configuration Nodes

Shared configuration across multiple nodes:

### JavaScript

```javascript
module.exports = function(RED) {
  function MyConfigNode(config) {
    RED.nodes.createNode(this, config);
    this.host = config.host;
    this.port = config.port;

    // Access credentials
    this.username = this.credentials.username;
    this.password = this.credentials.password;
  }

  RED.nodes.registerType("myconfig", MyConfigNode, {
    credentials: {
      username: { type: "text" },
      password: { type: "password" }
    }
  });
};
```

### HTML

```html
<script type="text/javascript">
  RED.nodes.registerType('myconfig', {
    category: 'config',
    defaults: {
      host: { value: "localhost", required: true },
      port: { value: 1883, required: true, validate: RED.validators.number() }
    },
    credentials: {
      username: { type: "text" },
      password: { type: "password" }
    },
    label: function() {
      return this.host + ":" + this.port;
    }
  });
</script>

<script type="text/html" data-template-name="myconfig">
  <div class="form-row">
    <label for="node-config-input-host">Host</label>
    <input type="text" id="node-config-input-host">
  </div>
  <div class="form-row">
    <label for="node-config-input-port">Port</label>
    <input type="text" id="node-config-input-port">
  </div>
  <div class="form-row">
    <label for="node-config-input-username">Username</label>
    <input type="text" id="node-config-input-username">
  </div>
  <div class="form-row">
    <label for="node-config-input-password">Password</label>
    <input type="password" id="node-config-input-password">
  </div>
</script>
```

### Using Config Node

```html
<div class="form-row">
  <label for="node-input-server">Server</label>
  <input type="text" id="node-input-server">
</div>

<script>
  defaults: {
    server: { value: "", type: "myconfig" }
  }
</script>
```

## Credentials

Credentials are stored encrypted, separate from flows.

### Definition

```javascript
RED.nodes.registerType("mynode", MyNode, {
  credentials: {
    apiKey: { type: "text" },      // Shown in UI
    apiSecret: { type: "password" } // Hidden in UI
  }
});
```

### Access

```javascript
function MyNode(config) {
  RED.nodes.createNode(this, config);

  // Access credentials
  const apiKey = this.credentials.apiKey;
  const apiSecret = this.credentials.apiSecret;
}
```

## Testing

Using node-red-node-test-helper:

```javascript
const helper = require("node-red-node-test-helper");
const myNode = require("../mynode.js");

describe('mynode Node', function() {
  afterEach(function() {
    helper.unload();
  });

  it('should be loaded', function(done) {
    const flow = [{ id: "n1", type: "mynode", name: "test" }];
    helper.load(myNode, flow, function() {
      const n1 = helper.getNode("n1");
      n1.should.have.property('name', 'test');
      done();
    });
  });

  it('should transform payload', function(done) {
    const flow = [
      { id: "n1", type: "mynode", wires: [["n2"]] },
      { id: "n2", type: "helper" }
    ];
    helper.load(myNode, flow, function() {
      const n1 = helper.getNode("n1");
      const n2 = helper.getNode("n2");
      n2.on("input", function(msg) {
        msg.should.have.property('payload', 'expected');
        done();
      });
      n1.receive({ payload: "input" });
    });
  });
});
```

Run tests:
```bash
npm test
```
