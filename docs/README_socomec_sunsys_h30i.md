# Socomec SUNSYS H30i

Read-only Modbus template for the Socomec SUNSYS H30i single-phase photovoltaic inverter.

## Validation status

Community-contributed and based on field reads from one SUNSYS H30i installation. The register interpretations below are preliminary and should be treated as **needs testing** on other hardware and firmware revisions. No control/write registers are included.

## Connection

- Interface: RS485, inverter terminal marked `XB4`
- Gateway: RS485-to-Ethernet/Wi-Fi gateway configured as a Modbus TCP server
- Modbus TCP port used during testing: `8899`
- Modbus unit/slave ID: `1`
- Function code: `03` (Read Holding Registers)
- Tested polling approach: one register per request, with approximately 500 ms between requests
- Avoid multiple simultaneous clients polling the inverter.

The gateway IP address is installation-specific and is intentionally not published.

## Addressing convention

The register numbers in this document use the conventional 4xxxx notation. The YAML template uses zero-based offsets:

`template address = documented register - 40001`

For example, register `40088` is configured with `address: 87`.

## Register map used by the template

| Register | Offset | Data type | Meaning | Scaling / unit |
|---:|---:|---|---|---|
| 40033 | 32 | uint16 | Operating state | Raw state code |
| 40034 | 33 | uint16 | Operating status flags | Raw bit field |
| 40081 | 80 | uint16 | AC frequency | 0.1 Hz |
| 40082 | 81 | uint16 | AC voltage | 0.1 V |
| 40088 | 87 | uint16 | AC active power | W |
| 40089 | 88 | int16 | AC reactive power | var |
| 40090 | 89 | uint16 | AC apparent power | VA |
| 40091 | 90 | uint16 | Power factor | 0.01 |
| 40098 | 97 | uint16 | PV input power | W |
| 40099 | 98 | uint16 | PV current | 0.1 A |
| 40101 | 100 | int16 | Inverter internal temperature | °C |
| 40122 | 121 | uint16 | PV voltage | V |
| 40147 | 146 | uint16 | Daily runtime | min |
| 40148 | 147 | uint16 | Lifetime runtime | h |
| 40152 | 151 | uint16 | Daily energy | 0.001 kWh |

The template deliberately exposes only a subset of the observed registers. Some additional registers were observed during exploratory scans but their meaning or scaling is not sufficiently confirmed for inclusion.

## Notes and limitations

- Register `40001` (offset 0) returned `8196` (`0x2004`) during testing. It is not included as a sensor because its meaning has not been established.
- The operating-state and status registers are exposed as raw numeric values. Their complete enumeration and bit definitions still require confirmation.
- The meaning of some temperature and auxiliary registers is uncertain; they are not included.
- The daily-energy register was observed as a 16-bit value with a 0.001 kWh scale. Verify rollover/reset behavior on your installation.
- Polling one register at a time with a delay was the reliable approach observed during initial testing. The 500 ms delay is a conservative field-tested recommendation, not a universal device requirement.
- This template is read-only. Do not add write registers without authoritative documentation and separate testing.

## Safety

Use at your own risk. Validate readings against the inverter display and confirm scaling before using the data for automation, energy accounting, or operational decisions. Never expose the Modbus gateway directly to the public internet.
