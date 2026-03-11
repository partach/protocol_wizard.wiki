Welcome to the protocol_wizard wiki!
# Protocol Wizard

**Universal protocol integration for Home Assistant**  
Add, configure, test, and control devices using standard protocols — **completely from the UI, no YAML, no restarts**.

<p align="center">
  <img src="https://github.com/partach/protocol_wizard/raw/main/pictures/pwz-config1.png" width="600" alt="Runtime entity configuration"/>
  <br><em>Add and configure sensors at runtime — no reboots required</em>
</p><br>

## Summary
Protocol Wizard is a **powerful, user-friendly integration** that lets you connect almost any device speaking a standard protocol ([Modbus](https://en.wikipedia.org/wiki/Modbus), [SNMP](https://en.wikipedia.org/wiki/Simple_Network_Management_Protocol), [MQTT](https://nl.wikipedia.org/wiki/MQTT), and more coming soon) without touching YAML files.

### But I have YAML today an i am not sure if i want to switch
Understandable, see [[Switching over from YAML]]. You can test drive!

### Key Features
- **Zero YAML** — full UI configuration (via the included Protocol Wizard Card)
- **Runtime entity creation** — add, edit, delete sensors, numbers, selects at any time
- **Live probing card** — read/write registers or OIDs instantly for testing
- **Device templates** — one-click import for popular devices (e.g., SDM630, Waveshare relays)
- **Multi-protocol support** — Modbus (serial + TCP/UDP) + SNMP (get/walk)
- **No restarts needed** — changes apply instantly
- **Advanced options** — scaling, offset, byte/word order, format strings, JSON options for selects

<p align="center">
  <img src="https://github.com/partach/protocol_wizard/raw/main/pictures/pwz-card-modbus.png" width="300" alt="Modbus Wizard Card"/>
  <img src="https://github.com/partach/protocol_wizard/raw/main/pictures/pwz-card-snmp.png" width="310" alt="SNMP Wizard Card"/>
    <img src="https://github.com/partach/protocol_wizard/raw/main/pictures/pwz-card-mqtt.png" width="290" alt="MQTT Wizard Card"/>
  <br><em>Probe and control any register in real-time with the included card</em>
</p>

Perfect for:
- Modbus energy meters (SDM630, SDM230, etc.)
- All MQTT devices
- Modbus enabled Inverters, Waveshare relays, digital inputs, etc.
- Generally all Modbus enabled devices
- SNMP-enabled switches, routers, UPS, printers
- Relay boards, industrial sensors, building automation
- Bacnet devices
- Ambition: Any device where you want to avoid YAML mess and maintenance

## Quick Start
1. Install via **HACS** (recommended; comming) or manual download
2. HACS --> Custom repository --> URL: partach/protocol_wizard, Type: Integration
2. Add Integration → Select **Protocol Wizard**
3. Choose protocol (Modbus or SNMP) → configure device
4. Add the **Protocol Wizard Card** to a dashboard → probe and create entities live!

## Supported Protocols
- **Modbus** — serial (RS-485) or TCP/UDP, multiple slaves
- **SNMP** — v1/v2c (get, walk), community or auth
- **MQTT** 
- **BacNet**

More coming based on popular demand (KNX, ...)

## Installation
See → [[Installation-Guide]]


## Getting Started
- [[Modbus‐Setup]]
- [[SNMP Setup]]
- [[MQTT Guide]]
- [[Using the Card]]
- [[Configuring Device]]
- [[Templates]]
- [[Switching over from YAML]]
- [[Advanced Options]]

## Support & Feedback
- **Report bugs / request features**: [GitHub Issues](https://github.com/partach/protocol_wizard/issues)
- **Discussions**: [GitHub Discussions](https://github.com/partach/protocol_wizard/discussions)
- **Buy me a coffee** if you love it! ☕ [PayPal](https://paypal.me/therealbean)

Made with ❤️ for the Home Assistant community.