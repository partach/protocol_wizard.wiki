# Modbus Setup

Protocol Wizard supports **Modbus RTU (serial)** and **Modbus TCP/UDP**.

<p align="center">
  <img src="https://github.com/partach/protocol_wizard/raw/main/pictures/pwz-config9.png" width="300" alt="Runtime entity configuration"/>
  <br><em>Modbus Device Setup</em>
</p>

### Step-by-Step
1. Add Integration → Select **Modbus**
2. Choose connection type:
   - **Serial** — RS-485/USB adapter (recommended for multi-device bus)
   - **TCP** — Ethernet gateway
   - **UDP** — rare, but supported
3. Fill in:
   - Device Name
   - Slave ID (usually 1)
   - Chose to use template or not
     - if not template:
       - Test register (e.g., 0 or 30001) + size (1–2)
     - If template select template (test register for connection is retrieved from template)
   - Serial: port, baudrate (9600/19200 common), parity, stopbits
   - TCP/UDP: host IP, port (502 default)
4. Integration auto-tests connection → success = ready!
   - If chosen for template then all entities are already created for you

### Tips for Reliable RS-485 Bus
- Use **120Ω termination resistors** at **both ends** only
- Use twisted-pair cable (A/B + ground)
- Max 32 devices per bus (or 247 with repeaters)
- Common issues: wrong baudrate, missing ground, reflections → use termination

<p align="center">
  <img src="https://github.com/partach/ha_modbus_wizard/raw/main/120ohm.png" width="600" alt="120 ohm"/>
  <br><em>how to apply the 120 ohm resistor with multiple devices attached on the bus</em>
</p>

### Using the Card
- Add **Protocol Wizard Card** to dashboard
- Select your Modbus device
- Read any register live (auto-detect type)
- Create permanent sensors with scaling, units, etc.

<p align="center">
  <img src="https://github.com/partach/protocol_wizard/raw/main/pictures/pwz-card-modbus.png" width="350" alt="Modbus Wizard Card"/>
  <br><em>Probe and control any register in real-time with the included card</em>
</p>

For modbus enter at least the address, data type and register type (leave auto for read if you do not know).
When trying to write to the device always select the right register type. Can only be  holding or Coil (discrete and input are read only)
Use 'Raw Mode' to skip internal decoding and paste the data in raw formats (Hex, Ascii, Binary)

Next: [Using the Card](Using-the-Card) or [Templates](Templates)