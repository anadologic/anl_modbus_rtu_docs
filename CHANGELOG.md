# AnadoLogic Modbus RTU release notes

## 1.0.1 · 31 December 2026

**Update existing designs.** This release fixes lost requests after a disturbed line. Ports, generics, registers and the C API are unchanged. Replace `rtl/` or the `ip/` folder and rebuild the FPGA image.

### Fixed

- **Valid requests lost after a line fault.** After a low stop bit, a break or a false start, v1.0.0 measured the 3.5-character silence up to half a bit too long, or ignored idle time that had already passed. A request sent right after the minimum silence was dropped without a reply. In targeted simulations v1.0.0 lost 10 of 22 requests on the native server and 2 of 6 on the packaged AXI4-Lite server. v1.0.1 loses none. The [gap timer](docs/native.md#pins-and-timing) now counts only idle time. Damaged frames never changed a table in either version.
- **Paths with spaces.** Both Nexys projects, the firmware and the MicroBlaze simulation build from a folder with spaces in its name.
- **IP Catalog limits.** The configuration dialog rejects clock and baud pairs outside 8 to 1048575 clocks per bit. v1.0.0 accepted them and failed at elaboration.

### Added

- A permanent recovery bench for the native and AXI4-Lite servers with exact limits after stop, break, false start and parity errors.
- [Line fault recovery on the board](reports/validation.md#line-fault-recovery), separate from the original 2,632 transactions, which were repeated on both new images.
- A C driver guide with examples, a separate register header and host tests. Existing includes keep working.
- `python verify_package.py --strict`, which also reports files that are missing from both the package and its manifest, and unexpected files.

### Tested configurations

| Evidence | Scope |
| --- | --- |
| [Simulation](reports/verification.md) | VHDL-93 RTL, VHDL-2008 tests in QuestaSim 10.7c and Vivado XSim 2023.2. Seven benches and 18 rejected fault injections. |
| [Implementation](reports/timing.md) | Vivado 2023.2, XC7A100T, 100 MHz. [Resource counts](reports/utilization.md) are tied to the reported builds. |
| [Board](reports/validation.md) | The same 2,632 transactions in 12 runs as v1.0.0 with new images, then 10 recovery runs. |
| [IP Catalog](reports/reproduction.md#ip-catalog-package) | Synthesis for one part in each of nine AMD families. Only Artix-7 ran on a board. |

The known limitations of 1.0.0 still apply.

## 1.0.0 · 31 December 2026

The first release provides a Modbus RTU server for half-duplex RS-485 with a native interface, a 32-bit AXI4-Lite wrapper, a C driver and two Nexys A7-100T reference designs. The [datasheet](docs/anl_modbus_rtu_datasheet.pdf) covers configuration, timing and integration.

### Configurations tested for 1.0.0

| Evidence | Scope |
| --- | --- |
| Simulation | VHDL-93 RTL, VHDL-2008 tests in QuestaSim 10.7c and Vivado XSim 2023.2. All functions, exceptions, quantity limits and gap limits. Table sizes 1/128, 16/2 and 128/1. |
| Implementation | Vivado 2023.2, XC7A100T, 100 MHz. |
| [Board](reports/nexys_a7_20261231.csv) | 2,632 transactions in 12 runs over RS-485. Native and MicroBlaze designs at 9600 8O1, 19200 8E1, 38400 8N2, 115200 8E1 and 115200 8N1. |
| IP Catalog | Synthesis for one part in each of nine AMD families. Only Artix-7 ran on a board. |

### Known limitations

- The core is a server (slave). It does not send requests, and it does not implement Modbus ASCII or TCP.
- Functions other than 01 to 06, 15 and 16 return exception code 01.
- Each table holds at most 128 words. Large tables use more logic and need a new timing check.
- Rates above 115,200 baud were not run on the board. Signal quality, long cables and buses with more than two nodes were not measured.
- Vendor tools, generated projects, firmware binaries and board bitstreams are excluded. Recreate the examples with the documented tools.

Use of the purchased source is governed by the commercial license supplied with the customer package.
