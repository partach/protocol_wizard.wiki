# Device Templates

Templates let you import pre-defined entities for popular devices with one click — no manual entry needed.

### How to Use
1. Go to your Protocol Wizard device → **Configure** (gear icon)
2. Select **Load Template**
3. Choose your device (SDM630, Waveshare relay, etc.)
4. Click Load → new entities appear instantly

### Creating Your Own
Templates are simple JSON files placed in `/config/custom_components/protocol_wizard/templates/`

Example structure:
```json
[
  {
    "name": "Phase 1 Voltage",
    "address": 0,
    "data_type": "float32",
    "register_type": "input",
    "rw": "read",
    "unit": "V",
    "scale": 1.0,
    "offset": 0.0,
    "byte_order": "big",
    "word_order": "big",
    "allow_bits": false
  }
]
```
For SNMP:
```
[
  {
    "name": "System Description",
    "address": "1.3.6.1.2.1.1.1.0",
    "data_type": "string",
    "read_mode": "get"
  }
]
```
Send your templates to me (@partach) — I can include them in future releases!
See existing templates: [SDM630](https://github.com/partach/protocol_wizard/blob/main/templates/modbus/SDM630-full.json?referrer=grok.com)