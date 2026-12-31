# Modbus RTU verification

Version 1.0.1. This release fixes requests lost after a line fault. The [recovery section](#recovery-after-line-faults) compares both versions.

## QuestaSim 10.7c

The v1.0.1 regression passed on 31 December 2026 with VHDL-93 RTL and VHDL-2008 testbenches. The batch script enables lint, synthesis and strict language checks for the RTL. It checks completion of each bench, collects UCDBs and exits with an error on a failed assertion or incomplete test.

Run these commands from the customer package root in PowerShell. Python 3 on PATH is required for the host vectors. No board or COM port is needed.

```powershell
$vsim = 'C:\questasim64_10.7c\win64\vsim.exe'
& $vsim -c -do 'do sim/run.do full'
& $vsim -c -do 'do sim/run.do board'
& $vsim -c -do 'do sim/run.do host'
```

The wire peer drives and samples serial pins and checks the start, data, parity, stop, direction and CRC timing. It keeps the expected bytes in a package store and compares them one at a time. It computes CRC by MSB-first polynomial division with reflected input and output, independently of the right-shifting RTL function. The reference ADU `01 03 00 00 00 0A C5 CD` anchors the byte and CRC order.

| Profile | Result | Principal checks |
| --- | --- | --- |
| native | Pass | 38 timed responses plus a snapshot read and silent cases. All eight functions, exceptions 01/02/03, unit boundaries, broadcasts, atomic commit, stale input protection, false starts, parity, stop, break, bad CRC and reset recovery |
| axil | Pass | 37 write and 43 read helper transactions, extra stalled and aborted accesses, all functions over the wire, independent AW/W order, R/B backpressure, WSTRB, SLVERR, mask, pending, clear and simultaneous set/clear |
| limits | Pass | Maximum 2,000-bit and 125-word reads, 1,968-bit and 123-word writes, invalid quantities, 256/257-byte ADUs, 64 seeded writes with a full-table scoreboard |
| banks | Pass | Two 32-bit address instances with 1/128 and 128/1 register and bit-word counts. Every table word, all 16 strobe patterns, last valid objects, invalid ranges and high-address aliases |
| board | Pass | Native Nexys top at 100 MHz, startup, counters, LEDs and all 16 switch combinations. Each setting checks a nominal request, a write at 98% of nominal bit time and a read at 102%. |
| recovery | Pass | Native and AXI4-Lite servers on one line. 166 gap limit cases in four formats and with fixed timeouts, 22 cases at 100 MHz. See [below](#recovery-after-line-faults). |
| host | Pass | All 52 requests from the Python default bench sequence at 115200 8E1 against the native top. Includes four silent cases, output mirrors and cumulative counters. Then 90 steps of the bench recovery plan at all five settings. |

The first four tests and `recovery` make up `full`. They use accelerated clock models with the RTL timing thresholds scaled in clock cycles. The board and host tests use the actual 10 ns clock. All seven also run in [Vivado XSim](#vivado-xsim-regression). Native timing tests include an exact t1.5 gap, one clock beyond t1.5, just below t3.5, consecutive frames separated by t3.5 and the fixed timer region. The host replay covers request generation and expected responses. It does not open a serial port or exercise a USB driver.

## Recovery after line faults

v1.0.0 could drop a valid request that followed a damaged frame. The receiver adds half a bit to its gap limit because it samples a good stop bit at the midpoint. After a low stop bit or a break the timer starts later, when the line returns high, but the half bit was still added. After a false start the timer restarted at the half-bit check and lost the idle time before it. The request arrived after a legal gap and was still treated as part of the damaged frame.

v1.0.1 counts only idle time on these three paths. An additional bench sent a valid write right after the minimum gap, and up to one bit later, following each kind of fault. QuestaSim and XSim gave identical results.

| Bench at 100 MHz, 19200 and 115200 8E1 | v1.0.0 | v1.0.1 |
| --- | --- | --- |
| Native server, single register write | 10 of 22 requests lost | 0 of 22 lost |
| Packaged AXI4-Lite server, two-register write | 2 of 6 requests lost, PENDING 0x60, no interrupt | 0 of 6 lost, both words written, interrupt raised |

The permanent recovery bench covers these cases for both servers at once.

| Item | Coverage |
| --- | --- |
| Before the valid request | A clean frame for another unit, a write with wrong parity, a write with a low last stop bit, the same write running into a break, a break alone, one false start and two short pulses |
| Gap | One clock below t3.5, exactly t3.5, one clock above and just under half a bit above. At 100 MHz also a quarter, a half and a full bit above. Inside the valid write, exactly t1.5 and one clock beyond it. |
| Link settings | 8E1, 8O1, 8N2 and 8N1 with scaled dividers, and 8E1 with the fixed timeouts. 19200 and 115200 8E1 at the real 100 MHz dividers. |
| Checks | No reply and no table change from a damaged frame or a gap that is too short. Otherwise one reply and one commit, exact event bits, and matching PENDING bits and interrupt in the AXI4-Lite server. |

## Vivado XSim regression

The same seven benches passed in XSim on 31 December 2026 with the same case counts. Run them without a QuestaSim license from the customer package root.

```powershell
vivado -mode batch -source sim/xsim.tcl
```

Add `-tclargs quick` to skip the two board-clock benches and the Python vectors. Look for `MODBUS XSIM PASS`. XSim can exit with code 0 after a failed assertion, so the script checks each transcript and sets the exit code. XSim supplies no coverage figure here.

During v1.0.0 development the first XSim attempt stopped with `Wire byte 1 got 01 expected XX`. The core sent the correct byte. The expected value, held in a procedure constant across a `wait`, had changed inside the simulator. The wire peer now holds its bytes in a package store. The RTL and the Questa stimulus did not change.

## Fault detection

Eighteen isolated copies of the RTL each received one fault. QuestaSim rejected all eighteen with a failed assertion and a nonzero exit code.

| Bench | Injected faults |
| --- | --- |
| native | Wrong CRC polynomial, missing parity check, t3.5 two bits short, missing t1.5 check, DE released one byte early, answered broadcast, address limit off by one, accepted bad CRC |
| limits | Coil write limit lowered to 1,960 |
| axil | Interrupt clear beats a new event, no error on a write to a read-only word |
| banks | Ignored write strobes |
| recovery | Half a bit too long after a low stop (v1.0.0), idle time lost after a false start (v1.0.0), recovery one clock early, recovery one clock late, low time counted as idle, accepted low stop bit |

## RTL code coverage

Questa merged the five `full` UCDBs with statement, branch, condition, expression, FSM and toggle instrumentation. Results are in `out/sim/full/coverage.txt`, `fsm.txt` and `terms.txt`.

| File | Statements hit | Branches hit | Conditions hit | FSM transitions hit | Toggle bins hit |
| --- | ---: | ---: | ---: | ---: | ---: |
| Package | 13/13 | 2/2 | 0/2 | — | — |
| Serial | 93/93 | 60/60 | 12/12 | 11/15 | 124/126 |
| Native slave | 146/146 | 129/129 | 42/42 | 12/12 | 524/896 |
| AXI4-Lite | 76/76 | 65/65 | 28/28 | — | 520/768 |

All 328 statement bins, 256 branch bins and 12 FSM states were hit. Questa's combined by-file metric was **92.57%**. Four receiver transitions listed by the tool jump from a non-idle state to start during initial arming. The state machine keeps the receiver idle while disarmed. Two package conditions correspond to rejecting an invalid generic divider at elaboration. These bins remain in the report. Toggle coverage is incomplete. The tests support the stated use cases and do not establish exhaustive correctness.

## Firmware simulation

**Passed on 31 December 2026** with Vivado XSim and Vitis 2023.2, the AXI project at 100 MHz and SW3:0 set to 0011 (115200 8E1). The simulation loaded the same ELF used for the [boot image](validation.md#images).

| Check | Observed result |
| --- | --- |
| Startup | Firmware initialized AXI and drove the LED word to 0x8000 |
| FC06 | The response echoed `01 06 00 00 BE EF B9 E6`. Interrupt handling changed the LED word to 0xEF00. |
| FC04 | The 23-byte response included words `4158 0003 CAFE 1234 0001 0001 0000 0000 BEEF` and CRC bytes `98 0E`. The second TX interrupt changed the LED word to 0xAF00. |
| Completion | The bench asserted pass at 11.683306 ms. The batch process returned zero and recorded `MODBUS MICROBLAZE SIM PASS` in `out/sim/mb/firmware.log`. |

The MicroBlaze testbench runs the Vitis ELF in the generated SoC using XSim. It checks startup, an FC06 write of 0xBEEF and a subsequent FC04 read of nine input registers, including the fixture identity, switch setting, interrupt counts and holding-register mirror. It compares full wire frames including CRC bytes against fixed vectors. Run `python build/axil.py --simulate` to rebuild and exercise this path.

See the [hardware validation](validation.md), [timing](timing.md) and [utilization](utilization.md).
