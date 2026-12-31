# Nexys A7-100T validation record

**31 December 2026 · v1.0.0 · 12 of 12 board runs passed.** Both designs answered Modbus requests from a PC over a physical RS-485 link at all five planned settings. The host checked **2,632 transactions** byte by byte with zero mismatches. Of these, 2,560 required an exact reply and 72 required silence.

## Hardware and method

- One Digilent Nexys A7-100T with an XC7A100T identified over JTAG, one Digilent PmodRS485 on JD and one Waveshare USB TO RS485 converter with an FT232R bridge, on a dedicated two-node bus. The bench guide gives the wiring. The FPGA held the images in volatile memory only.
- The bench runner programmed the FPGA before every run, so all counters and tables started at zero and the switches were sampled again. The PC ran Python 3.11.1 and pySerial 3.5 on 64-bit Windows 10.
- The host script compares each complete reply, including its CRC, with the expected bytes and then checks for trailing data. For silent cases it waits at least 250 ms for a first byte.
- The photographs below show the bench. A+ of the converter goes to Y and A of the Pmod, and B− goes to B and Z. No ground wire joins the two nodes. Jumper JP1 is open, so the 120 Ω termination of the Pmod is off.

![Bench overview with the PC cable, the converter, the two-wire bus, the PmodRS485 and the Nexys A7 board. The TXD light shows a request being sent.](../docs/images/bench_overview.jpg)

![Close view of the Pmod terminals. A red link joins Y and A, a blue link joins Z and B. The JD pin names and the open jumper JP1 are marked.](../docs/images/bench_wiring.jpg)

## Results by link

| SW3:0 | Link | Native | AXI4-Lite boot |
| --- | --- | ---: | ---: |
| 0000 | 19,200 8E1 | 58 passed | 58 passed |
| 0101 | 9,600 8O1 | 58 passed | 58 passed |
| 1010 | 38,400 8N2 | 58 passed | 58 passed |
| 0011 | 115,200 8E1 | 1,084 passed | 1,084 passed |
| 1111 | 115,200 8N1 | 58 passed | 58 passed |

Each run has 58 cases. At 115,200 baud 8E1, each design also passed one long run with 500 pairs of random multiple writes and read-backs, 1,026 cases. Before the final bench, one trial of the first setting passed on both designs and one load attempt stopped because the board had no power. Both are excluded from these totals.

The host sent 33,564 bytes and received 28,300 bytes in total. The [complete record](nexys_a7_20261231.csv) lists every request, expected reply, received reply and host time.

## What each run checks

| Group | Checks |
| --- | --- |
| Identity | Fixture identifier, switch setting and discrete inputs through FC02 and FC04 |
| Functions | FC01, FC02, FC03, FC04, FC05, FC06, FC0F and FC10, an unaligned ten-bit coil write and the output mirrors |
| Exceptions | Code 01 for an unsupported function, code 02 for an address outside the table, code 03 for a bad value and a bad length |
| Silent cases | A request for another unit, a broadcast read, a broadcast write that must take effect, and a corrupted CRC |
| Line faults | A write sent with the wrong parity or stop bits and a three-byte fragment. Neither may produce a reply or change the register. |
| Counters | The FPGA counted exactly the replies, writes, one CRC error and two line errors that the host caused |

In the AXI4-Lite design, the MicroBlaze firmware updates these counters from the interrupt. The counter checks therefore cover interrupt delivery as well.

After the last case the host sets coils 0 to 7, so LD7 to LD0 all light. LD12 is lit because the run contains intentional faults. LD11 to LD8 show 0101, the last digit of 0x5AA5 in holding register 0.

![The Nexys A7 after a completed run, with the meaning of each LED group.](../docs/images/bench_panel.jpg)

## Images

| Fixture | File relative to repository root | SHA-256 |
| --- | --- | --- |
| Native | `out/build/nexys_modbus.bit` | `4881edf4e5f95da9439d17400d4cf48a3e57854f4e283d25248db97f72f22a6e` |
| AXI4-Lite boot | `out/build/axil/nexys_axil_boot.bit` | `73e8404acec4b41c8ddafdc0474e19054534240224d66445b477da931287f2b0` |
| MicroBlaze application | `out/build/axil/modbus.elf` | `92e4d4269f863c3076a02a6b9ef3dbfae3a46045d1ce4b2923fe5890ac813f07` |

The `image` column of the record holds the first 12 digits of the programmed file. The AXI boot image contains the listed ELF. New builds can produce different hashes. Generated files are excluded from Git.

## Scope

The bench covers interoperability and function on one short two-node bus with one converter. Signal levels, edge timing, bus turnaround, long cables, many nodes and noise were not measured. The test is not a Modbus conformance certificate. The host script cannot place gaps between characters accurately over USB, so the exact t1.5 and t3.5 limits rest on [simulation](verification.md).
