# Socomec SUNSYS H30i

Read-only Modbus template for the Socomec SUNSYS H30i single-phase photovoltaic inverter.

## Validation status

Community-contributed and based on field reads from one SUNSYS H30i installation. Register meanings and scaling were cross-checked against the inverter's front-panel LCD where noted in the source register investigation. This is not an official Socomec register map and should be treated as **needs testing** on other hardware and firmware revisions.

No control/write registers are included.

## Connection

- Inverter: Socomec SUNSYS H30i, single-phase, nominal 3 kW
- RS485 terminal: marked `XB4`
- Gateway: Waveshare RS485-to-Ethernet gateway, configured as a TCP server
- Modbus TCP port used during testing: `8899`
- Modbus unit/slave ID: `1`
- Function code: `03` (Read Holding Registers)
- Tested polling approach: one register per request, approximately 500 ms between requests
- Avoid multiple simultaneous clients polling the inverter.

The gateway IP address is installation-specific and is intentionally not published.

## Addressing convention

Register numbers in this document use conventional 4xxxx notation. The YAML template uses zero-based offsets:

`template address = documented register - 40001`

For example, register `40088` is configured with `address: 87`.

## Register map included in the template

| Register | Offset | Data type | Meaning | Scaling / unit | Poll group |
|---:|---:|---|---|---|---|
| 40033 | 32 | uint16 | Operating state | Raw state code | Medium |
| 40034 | 33 | uint16 | Operating status flags | Raw bit field | Medium |
| 40037 | 36 | uint16 | System status word | Raw status word | Slow |
| 40081 | 80 | uint16 | AC grid frequency | 0.1 Hz | Medium |
| 40082 | 81 | uint16 | AC grid voltage | 0.1 V | Medium |
| 40085 | 84 | uint16 | AC output current | 0.1 A | Medium |
| 40088 | 87 | uint16 | AC active power | W | Fast |
| 40089 | 88 | int16 | AC reactive power | var | Medium |
| 40090 | 89 | uint16 | AC apparent power | VA | Medium |
| 40091 | 90 | uint16 | Power factor | 0.01 | Medium |
| 40097 | 96 | uint16 | Insulation resistance (RISO) | kΩ | Slow |
| 40098 | 97 | uint16 | PV DC input power | W | Fast |
| 40099 | 98 | uint16 | PV DC string current | 0.1 A | Medium |
| 40101 | 100 | int16 | Inverter internal temperature | °C | Slow |
| 40122 | 121 | uint16 | PV DC string voltage | V | Medium |
| 40147 | 146 | uint16 | Daily runtime | min | Slow |
| 40148 | 147 | uint16 | Total lifetime runtime | h | Slow |
| 40150–40151 | 149–150 | uint32 | Total lifetime energy yield | 0.001 kWh | Slow |
| 40152 | 151 | uint16 | Daily energy yield | 0.001 kWh | Slow |
| 40154 | 153 | uint16 | Historical peak AC power | W | Slow |

All template addresses are zero-based offsets. The 32-bit lifetime energy value is read from two consecutive holding registers, high word first (big-endian).

## Observed values and interpretation notes

- Operating state, register 40033: `1` was observed while the inverter was on; `4097` (`0x1001`) was observed in low-light standby.
- Status flags, register 40034: `768` (`0x0300`) was observed during grid-tied operation; `128` (`0x0080`) during twilight standby; `0` during night idle.
- System status word, register 40037: `205` (`0x00CD`) during grid-tied operation and `181` (`0x00B5`) during twilight standby.
- AC active power, register 40088, was compared with the LCD's active-power reading.
- AC apparent power, register 40090, and power factor, register 40091, were compared with the LCD's corresponding readings.
- RISO, register 40097, was compared with the LCD insulation-resistance reading.
- Internal temperature, register 40101, was compared with the LCD internal-temperature reading.
- Daily runtime, register 40147, was compared with the LCD runtime display (minutes).
- Lifetime runtime, register 40148, was compared with the LCD total runtime.
- Lifetime energy, registers 40150–40151, uses a 32-bit big-endian value with a 0.001 kWh scale and was compared with the LCD lifetime energy yield.
- Daily energy, register 40152, uses a 0.001 kWh scale and was compared with the LCD daily yield.
- Historical peak power, register 40154, was compared with the LCD maximum-power reading.

These are observations from one inverter, not guaranteed code definitions for every SUNSYS model or firmware.

## Polling recommendations

The gateway was most reliable with single-register reads and approximately 500 ms between requests. In Home Assistant Modbus Manager, configure **Wait between requests** to `500` milliseconds. The template uses the Fast group only for AC and PV power; other telemetry is Medium or Slow. The actual intervals are configurable in the hub options (the repository defaults are Fast 10 s, Medium 30 s, Slow 600 s).

Do not run a second Modbus polling client against the same gateway at the same time.

## Known limitations

- Register `40001` (offset 0) returned `8196` (`0x2004`) during testing. It is not included because its meaning was not established.
- The state and status registers are exposed as raw numeric values; their complete enumeration and bit definitions have not been established.
- Other observed registers are omitted where their meaning, scale, or interpretation was uncertain.
- Verify daily counter reset behavior and lifetime-energy rollover on your own inverter.
- No write/control registers are included.

## Safety

Use at your own risk. Validate readings against the inverter display before using them for automations or energy accounting. RS485 wiring at the inverter must be performed by qualified personnel with the appropriate electrical isolation procedures. Never expose the Modbus gateway directly to the public internet.
