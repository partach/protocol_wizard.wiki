For those wanting to try but are hesitant, there is good news.<br>
You can keep your YAML in tact, including sensors and dip your feet in the water first.<br>
See below code example. It is an existing YAML file example before switch over<br>
1) Install the protocol wizzard [[Installation Guide]]. ***But don't restart HA yet!***<br>
2) In the yaml file for your modbus (or other type of) device, use a non existing directory for the host/port (add one character for example).
   - in the example i used 'testdev' directory while that normally is dev (see example below)
   - If you only declare one device in the yaml file you can also opt for placing a # mark in configuration.yaml in front of where the yaml is loaded.
3) Save the file, now reboot.
4) On boot, the modbus setup of that device will fail but all entities stay intact! (allthough no data is logged during trial period)
5) Add integration protocol_wizard, add your device using same basic settings and port [[Modbus‐Setup]], [[Configuring Device]]
  - Tip: Use template SDM630 in the example below when installing this device.
6) All Entities will appear.
7) If you don't like what you see, Delete the device (in the hub window via 3-dot menu of the device)
8) Replace 'testdev' in the yaml file back to 'dev'. 
9) Reboot HA again.
10) All back to original state.

existing YAML created device example:
```
- name: SDM630
  type: serial
  port: /testdev/serial/by-id/usb-FTDI_FT232R_USB_UART_B001A4LY-if00-port0
  baudrate: 9600
  bytesize: 8
  method: rtu
  parity: N
  stopbits: 1

  # Sensors
  sensors:
    - name: Phase_1_line_to_neutral_volts
      data_type: float32
      precision: 2
      address: 0
      input_type: input
      slave: 1
      unit_of_measurement: Volts
      unique_id: SDM630.param1
    - name: Phase_2_line_to_neutral_volts
      data_type: float32
      precision: 2
      address: 2
      input_type: input
      slave: 1
      unit_of_measurement: Volts
      unique_id: SDM630.param2

... etc.
```