# Modbus Setup

Protocol Wizard supports **Modbus RTU (serial)** and **Modbus TCP/UDP**.

### Step-by-Step
1. Add Integration → Select **Modbus**
2. Choose connection type:
   - **Serial** — RS-485/USB adapter (recommended for multi-device bus)
   - **TCP** — Ethernet gateway
   - **UDP** — rare, but supported
3. Fill in:
   - Device Name
   - Slave ID (usually 1)
   - Test register (e.g., 0 or 30001) + size (1–2)
   - Serial: port, baudrate (9600/19200 common), parity, stopbits
   - TCP/UDP: host IP, port (502 default)
4. Integration auto-tests connection → success = ready!

### Tips for Reliable RS-485 Bus
- Use **120Ω termination resistors** at **both ends** only
- Use twisted-pair cable (A/B + ground)
- Max 32 devices per bus (or 247 with repeaters)
- Common issues: wrong baudrate, missing ground, reflections → use termination

### Using the Card
- Add **Protocol Wizard Card** to dashboard
- Select your Modbus device
- Read any register live (auto-detect type)
- Create permanent sensors with scaling, units, etc.

Next: [Using the Card](Using-the-Card) or [Templates](Templates)