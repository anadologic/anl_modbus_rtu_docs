# Modbus RTU resource use

Version 1.0.1. Vivado 2023.2, routed on an XC7A100T-CSG324-1 at 100 MHz on 31 December 2026. Both examples use two RX synchronization stages, 16 holding registers, 16 input registers, 32 coils and 32 discrete inputs.

## IP instances

| Instance | LUTs | Flip-flops | LUT RAM | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native, `dut` | 1,422 | 1,293 | 0 | 0 | 0 |
| AXI4-Lite including its native engine, `soc_i/rtu/U0` | 2,377 | 1,730 | 0 | 0 | 0 |
| Native engine inside AXI4-Lite, `soc_i/rtu/U0/slave` | 1,860 | 1,332 | 0 | 0 | 0 |

Read each row independently. The AXI4-Lite row includes the third row. Vivado optimizes the instance in the context of the surrounding design. Unit ID and selected local inputs are fixed in the native example and programmable in the AXI system. Larger tables increase storage and multiplexing costs. The recovery fix added 28 LUTs and 9 flip-flops to the native server since v1.0.0.

## Complete projects

| Top | LUTs | Logic LUTs | LUT RAM | Shift LUTs | Flip-flops | RAMB36 | DSPs | IOBs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `nexys_modbus` | 1,428 | 1,428 | 0 | 0 | 1,378 | 0 | 0 | 26 |
| `nexys_axil` | 5,104 | 4,903 | 68 | 133 | 4,367 | 32 | 3 | 26 |

The processor design includes a MicroBlaze, 128 KiB of local BRAM, SmartConnect, interrupt controller, GPIO and debug module. Both complete projects use zero RAMB18 blocks. See the generated `hierarchy.rpt` and `utilization.rpt` in `out/build/` and `out/build/axil/` after rebuilding. See also [timing](timing.md). The [IP Catalog package](reproduction.md#ip-catalog-package) was also synthesized on nine device families.
