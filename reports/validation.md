# Nexys A7-100T validation record

**31 December 2026 · v1.0.1 · 12 of 12 board runs and 10 of 10 recovery runs passed.** Both designs were rebuilt after the [receiver fix](verification.md#recovery-after-line-faults) and answered Modbus requests from a PC over a physical RS-485 link at all five planned settings. The host checked **2,632 transactions** byte by byte with zero mismatches. Of these, 2,560 required an exact reply and 72 required silence. In separate runs the host then caused [200 line faults](#line-fault-recovery) and checked 820 steps, also with zero mismatches.

The plan is the same as for v1.0.0. The [v1.0.0 record](nexys_a7_20261231.csv) remains in the package. It did not contain a request right after a line fault, so it could not show the problem fixed in this version.

## Hardware and method

- One Digilent Nexys A7-100T with an XC7A100T identified over JTAG, one Digilent PmodRS485 on JD and one Waveshare USB TO RS485 converter with an FT232R bridge, on a dedicated two-node bus. The bench guide gives the wiring. The FPGA held the images in volatile memory only.
- The bench runner programmed the FPGA before every run, so all counters and tables started at zero and the switches were sampled again. The PC ran Python 3.11.1 and pySerial 3.5 on 64-bit Windows 10.
- The host script compares each complete reply, including its CRC, with the expected bytes and then checks for trailing data. For silent cases it waits at least 250 ms for a first byte.
- The photographs below show the bench. They were taken during the v1.0.0 runs. A+ of the converter goes to Y and A of the Pmod, and B− goes to B and Z. No ground wire joins the two nodes. Jumper JP1 is open, so the 120 Ω termination of the Pmod is off.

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

Each run has 58 cases. At 115,200 baud 8E1, each design also passed one long run with 500 pairs of random multiple writes and read-backs, 1,026 cases. The bench was restarted once before the first transaction because the switches were still at 1111. No run failed or was repeated.

The host sent 33,564 bytes and received 28,300 bytes in total. The [complete record](nexys_a7_v1.0.1.csv) lists every request, expected reply, received reply and host time.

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

## Line fault recovery

After the planned runs at each setting, the bench loaded each image again and ran the recovery plan once. The [recovery record](nexys_a7_v1.0.1_recovery.csv) lists all 820 steps.

| Fault, 50 times each | Stimulus on the wire |
| --- | --- |
| Damaged write | A complete write of 0xDEAD to register 1, sent without the expected parity or stop bit. At every setting the receiver finds a low bit where it expects the last stop bit. |
| Low stop | One zero character that stays low through its stop bit and returns high at the end of it |
| Break | Low for 20 bit times |
| False start | Low for a quarter of a bit |

After every fault the host checked four things.

1. The server sent nothing.
2. The next write to register 0 got an exact reply.
3. Register 0 held the new value and register 1 still held its old value.
4. The counters rose by one write and one line error, and by exactly the replies that were sent. No CRC error was counted.

**Timing method.** The converter's own UART timed every fault. The host selected its baud rate and format, for example four times the link rate for a pulse of a quarter bit. The idle time after a fault was a pause in the PC program of 2, 3, 5, 10 and 25 ms beyond the 3.5-character limit. The host measured 7.6 to 45.7 ms between the end of a fault and the next write. USB adds to that, so the real gap on the wire was longer than the recorded value and was not measured.

**Checked in simulation only.** The board runs show that both designs recover after real line faults. They do not test the first legal clock after a fault. These limits rest on the [recovery bench](verification.md#recovery-after-line-faults): gaps from one clock below t3.5 to one bit above it, the exact t1.5 limit after a fault, single parity errors, and two false starts in a row.

## Images

| Fixture | File relative to repository root | SHA-256 |
| --- | --- | --- |
| Native | `out/build/nexys_modbus.bit` | `ef90240de5bb4db4aaaa83c86861a325be541a94a13fe2c48c0c34bf03e92142` |
| AXI4-Lite boot | `out/build/axil/nexys_axil_boot.bit` | `06ba2b945823f9ea8670c67547c436e334b01eb18c4c7cf3469f00160f5ef5d9` |
| MicroBlaze application | `out/build/axil/modbus.elf` | `1c2da37c28e006cc0120057e342b3b592c9b087d5e1417b75187b1fa6052a866` |

The `image` column of both records holds the first 12 digits of the programmed file. The AXI boot image contains the listed ELF. New builds can produce different hashes. Generated files are excluded from Git.

## Scope

The bench covers interoperability and function on one short two-node bus with one converter. Signal levels, edge timing, bus turnaround, long cables, many nodes and noise were not measured. The test is not a Modbus conformance certificate. The host script cannot place gaps between characters accurately over USB, so the exact t1.5 and t3.5 limits rest on [simulation](verification.md).
