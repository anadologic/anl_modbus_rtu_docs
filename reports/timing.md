# Modbus RTU timing and routed checks

Vivado 2023.2 implemented both Nexys A7-100T designs on 31 December 2026 with a **10.000 ns system clock**. Both met timing at 100 MHz. These figures belong to the v1.0.1 images used on the [board](validation.md) and apply to the complete reference designs with default table sizes. Maximum frequency has not been characterized. Placement varies between versions and builds, so compare the slack with the constraint and not between versions. See the [reproduction record](reproduction.md).

| Post-route metric | Native | MicroBlaze AXI4-Lite |
| --- | ---: | ---: |
| Worst setup / maximum-delay slack | +0.697 ns | +1.331 ns |
| Worst hold slack | +0.060 ns | +0.031 ns |
| Worst pulse-width slack | +4.500 ns | +3.750 ns |
| Total negative setup / hold slack | 0 / 0 ns | 0 / 0 ns |
| Unconstrained internal endpoints | 0 | 0 |
| Routed / routable nets | 2,429 / 2,429 | 8,225 / 8,225 |
| Nets with routing errors | 0 | 0 |
| RX synchronizer interstage setup slack | +9.241 ns | +9.272 ns |

## JD timing

The constraints cut asynchronous pad input paths for reset, the four switches and RX. All stages following the first synchronizer register remain timed. The 16 LED outputs have no external capture clock and are false paths. Vivado records six input and sixteen output delay notices for these exceptions. The three RS-485 outputs each have a 10 ns datapath-only maximum from the system clock to the pad.

| Pad | Function | Native slack | AXI slack |
| --- | --- | ---: | ---: |
| H4 | JD1 receiver enable | +1.434 ns | +2.484 ns |
| H1 | JD2 transmit | +0.697 ns | +3.034 ns |
| G3 | JD4 driver enable | +1.272 ns | +2.463 ns |

The routed check passed on both checkpoints. JD3 (G1) reaches exactly one first-stage register, `rx_pipe_reg[1]`, with ASYNC_REG set. Both direction pins come from the same registered control and TX comes from the serial output register. These pad checks cover FPGA delays only. The [board tests](validation.md) cover the transceiver and cable functionally, without timing measurements.

## Warning review

Both synthesis and implementation runs completed with zero errors and zero critical warnings. The native routed DRC and methodology reports contained zero violations. The processor design retained these warnings.

- One RTSTAT-10 DRC entry reports 25 nets without routable loads. The listed reset nets are in generated SmartConnect logic.
- Two LUTAR-1 entries identify LUT-driven asynchronous reset controls in the MicroBlaze Debug Module.
- One TIMING-9 methodology entry flags a clock crossing. The clock interaction report classifies the JTAG DRCK and UPDATE clocks as asynchronous to sys_clk. The detailed CDC reports, including those run with waivers disabled, show only informational CDC-3 entries (6 native, 19 AXI). The methodology warning remains open.

The build emits `timing.rpt`, `check_timing.rpt`, `route.rpt`, `io.rpt`, `jd_*.rpt`, `input_sync.rpt`, `drc.rpt`, `methodology.rpt` and `cdc.rpt`. Running the pin check adds `all_cdc.rpt` and `clocks.rpt` to each build directory. See rebuild instructions.
