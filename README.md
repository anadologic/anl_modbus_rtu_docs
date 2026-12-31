# AnadoLogic Modbus RTU

**Modbus RTU server for VHDL designs and AXI4-Lite systems on RS-485**

`anl_modbus_rtu` · v1.0.1 · 31 December 2026

[**Open the datasheet (PDF)**](docs/anl_modbus_rtu_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [License](LICENSE) · [Release notes](CHANGELOG.md)

Add a Modbus server (slave) to an FPGA without protocol software. The core receives requests, checks timing, parity and CRC, updates its tables, controls the RS-485 driver and sends the reply. Connect the tables directly to logic or use them from a processor. The package includes synthesizable VHDL-93 source, a Vivado IP Catalog package, self-checking tests for Vivado XSim and QuestaSim, a C driver and two Nexys A7-100T designs.

Version 1.0.1 fixes [requests lost after a line fault](CHANGELOG.md#fixed). Designs that use 1.0.0 should be updated. Ports, registers and the C API are unchanged.

![A serial engine and an RTU engine connect the RS-485 transceiver to four data tables.](docs/images/architecture.svg)

## Choose an interface

| | Native server | AXI4-Lite server |
| --- | --- | --- |
| Integration | Tables and events as VHDL ports | 32-bit memory-mapped slave and C driver |
| Functions | 01, 02, 03, 04, 05, 06, 15 and 16 | The same engine |
| Tables | 1 to 128 words and 1 to 128 groups of 16 bits | The same sizes, readable and writable by software |
| Settings | Unit, bit period and format as inputs | Unit, bit period and format as registers |
| Events | Eight one-clock pulses | Eight sticky bits and one level interrupt |
| Processor | Not required | Not needed for replies. Supplies inputs and reads writes. |

The reset setting is unit 1 at 19,200 baud 8E1. The core also supports 8O1, 8N2 and 8N1.

![Driver enable rises after 3.5 silent characters and stays high through the last stop bit of the reply.](docs/images/timing.svg)

## What was tested?

**12 of 12 board runs passed** on the Nexys A7-100T. A PC sent 2,632 transactions over a physical RS-485 link and compared every reply byte by byte.

![A PC sends requests through a USB to RS-485 converter and a two-wire bus to a PmodRS485 on the Nexys A7, where the FPGA answers.](docs/images/bench_overview.jpg)

| Link | Native | AXI4-Lite with MicroBlaze |
| --- | ---: | ---: |
| 19,200 8E1 | 58 passed | 58 passed |
| 9,600 8O1 | 58 passed | 58 passed |
| 38,400 8N2 | 58 passed | 58 passed |
| 115,200 8E1 | 1,084 passed | 1,084 passed |
| 115,200 8N1 | 58 passed | 58 passed |

Every run covered all eight functions, exceptions 01, 02 and 03, broadcast, a foreign unit, a bad CRC, wrong character framing and an incomplete frame. The counters inside the FPGA matched the traffic. Ten more runs then damaged the line 200 times on purpose. After every fault the next write was answered and took effect once. The tests used one short two-node bus. They do not measure signal quality and are not a Modbus conformance certificate.

## Inspect the evidence

| Report | What to look for |
| --- | --- |
| [Verification](reports/verification.md) | Seven benches pass in QuestaSim and Vivado XSim. 92.57% merged RTL coverage by file, exact gap limits, recovery after line faults and 18 rejected fault injections. |
| [Utilization](reports/utilization.md) | 1,422 LUTs for the native server and 2,377 LUTs with AXI4-Lite. No block RAM or DSPs. |
| [Post-route timing](reports/timing.md) | Both designs met 100 MHz. Check pad delays, crossings and reviewed warnings. |
| [Hardware validation](reports/validation.md) | Bench photographs, wiring, case list, image hashes and [every transaction in CSV](reports/nexys_a7_v1.0.1.csv). |
| [Reproduction](reports/reproduction.md) | Rebuilds in folders with and without spaces, input fingerprints and the IP Catalog checks across nine AMD families. |

## Commercial package

Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it. The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law.

This repository contains documentation and test evidence. The customer ZIP contains the implementation, tests, scripts, board examples, C driver and the same license. See the [documentation notice](NOTICE.md).

[AnadoLogic](https://www.anadologic.com/) · [Contact the engineering team](mailto:info@anadologic.com)
