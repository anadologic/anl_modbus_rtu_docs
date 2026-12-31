# Modbus RTU resource use

Vivado 2023.2, routed on an XC7A100T-CSG324-1 at 100 MHz on 31 December 2026. Both examples use two RX synchronization stages, 16 holding registers, 16 input registers, 32 coils and 32 discrete inputs.

## IP instances

| Instance | LUTs | Flip-flops | LUT RAM | RAMB36 | DSPs |
| --- | ---: | ---: | ---: | ---: | ---: |
| Native, `dut` | 1,394 | 1,284 | 0 | 0 | 0 |
| AXI4-Lite including its native engine, `soc_i/rtu/U0` | 2,332 | 1,710 | 0 | 0 | 0 |
| Native engine inside AXI4-Lite, `soc_i/rtu/U0/slave` | 1,816 | 1,312 | 0 | 0 | 0 |

Read each row independently. The AXI4-Lite row includes the third row. Vivado optimizes the instance in the context of the surrounding design. Unit ID and selected local inputs are fixed in the native example and programmable in the AXI system. Larger tables increase storage and multiplexing costs.

## Complete projects

| Top | LUTs | Logic LUTs | LUT RAM | Shift LUTs | Flip-flops | RAMB36 | DSPs | IOBs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `nexys_modbus` | 1,400 | 1,400 | 0 | 0 | 1,369 | 0 | 0 | 26 |
| `nexys_axil` | 5,056 | 4,855 | 68 | 133 | 4,347 | 32 | 3 | 26 |

The processor design includes a MicroBlaze, 128 KiB of local BRAM, SmartConnect, interrupt controller, GPIO and debug module. Both complete projects use zero RAMB18 blocks. See the generated `hierarchy.rpt` and `utilization.rpt` in `out/build/` and `out/build/axil/` after rebuilding. See also [timing](timing.md). The [IP Catalog package](reproduction.md#ip-catalog-package) was also synthesized on nine device families.
