# AnadoLogic Modbus RTU release notes

## 1.0.0 · 31 December 2026

The first release provides a Modbus RTU server for half-duplex RS-485 with a native interface, a 32-bit AXI4-Lite wrapper, a C driver and two Nexys A7-100T reference designs. The [datasheet](docs/anl_modbus_rtu_datasheet.pdf) covers configuration, timing and integration.

### Tested configurations

| Evidence | Scope |
| --- | --- |
| [Simulation](reports/verification.md) | VHDL-93 RTL, VHDL-2008 tests in QuestaSim 10.7c and Vivado XSim 2023.2. All functions, exceptions, quantity limits and gap limits. Table sizes 1/128, 16/2 and 128/1. |
| [Implementation](reports/timing.md) | Vivado 2023.2, XC7A100T, 100 MHz. [Resource counts](reports/utilization.md) are tied to the reported builds. |
| [Board](reports/validation.md) | 2,632 transactions in 12 runs over RS-485. Native and MicroBlaze designs at 9600 8O1, 19200 8E1, 38400 8N2, 115200 8E1 and 115200 8N1. |
| [IP Catalog](reports/reproduction.md#ip-catalog-package) | Synthesis for one part in each of nine AMD families. Only Artix-7 ran on a board. |

### Known limitations

- The core is a server (slave). It does not send requests, and it does not implement Modbus ASCII or TCP.
- Functions other than 01 to 06, 15 and 16 return exception code 01.
- Each table holds at most 128 words. Large tables use more logic and need a new timing check.
- Rates above 115,200 baud were not run on the board. Signal quality, long cables and buses with more than two nodes were not measured.
- Vendor tools, generated projects, firmware binaries and board bitstreams are excluded. Recreate the examples with the documented tools.

Use of the purchased source is governed by the commercial license supplied with the customer package.
