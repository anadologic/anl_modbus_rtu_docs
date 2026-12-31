# Modbus RTU reproducibility

Version 1.0.1. The checks below ran on 31 December 2026 with QuestaSim 10.7c, Vivado and Vitis 2023.2, GCC 6.3.0 and Python 3.11.1 on 64-bit Windows. The FPGA projects were built from two clean copies of the sources, one in a short path and one in a path that contains a space.

| Check | Result |
| --- | --- |
| Questa regression, board and host benches | All seven passed with zero errors and warnings. Merged code coverage by file was 92.57%. |
| Vivado XSim regression | The same seven benches passed with the same case counts, started from the path with a space. |
| Line fault cases that v1.0.0 failed | None of 22 native and 6 AXI4-Lite requests lost, in both simulators. See the [verification report](verification.md#recovery-after-line-faults). |
| Fault injection | Eighteen of eighteen faulty RTL copies were rejected. See the [verification report](verification.md#fault-detection). |
| Native FPGA build | Timing met in both copies with identical setup and hold slack. |
| MicroBlaze FPGA build | Timing met in both copies with identical slack and resource counts. |
| MicroBlaze firmware simulation | Passed in XSim in both copies. The short path used the ELF of the board-tested image. |
| Routed pin check | Passed on both designs in both copies. |
| C driver | The host tests passed. The driver and both guide examples compile as C99 without warnings. |

The [board tests](validation.md) used the images from the short path. Bitstreams contain a build time and are not identical between builds.

## Input fingerprints

For each group, sort the file paths relative to the package root, using forward slashes and ordinal order. For each file, feed the UTF-8 path, one zero byte and the file bytes with CRLF converted to LF into a single SHA-256 digest.

| Input group | Files | SHA-256 |
| --- | ---: | --- |
| `rtl` | 4 | `05ef591f7522b360bbb206825add1f8201e1b8f40dd0c8637141286722d5a3e2` |
| `rtl`, `sim`, `tb` | 14 | `d74b56ef95f25c4dba62686cca6e146a835eaeeb517b038357f35bc5853f1940` |
| `build`, `examples`, `rtl`, `sim`, `sw`, `tb` | 37 | `6e957dfcf345f79a90269e677f7c1e1f98ab1186f958983fe39297449babeedc` |
| `ip` | 6 | `1900ffeb9fed5299c5dfb6c54ceacdfbc4f4c123ad6b9b503429686ad40865bc` |

| Board record | SHA-256 |
| --- | --- |
| `nexys_a7_v1.0.1.csv` | `96b3591b51523455fdcb4aab1976c5b8d8941d9798f718a7ea8cb6a60071f961` |
| `nexys_a7_v1.0.1_recovery.csv` | `505447bd45bbdceffe58c18c578335a45588e687fd2c5145d87867de13eb0e12` |
| `nexys_a7_20261231.csv`, v1.0.0, unchanged | `cde270983be5349a186538d109cde6634546e4b236d0ec28b45171656751ff67` |

## IP Catalog package

The IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. Its catalog entry was instantiated and synthesized out of context for one part in each listed family, with default table sizes. Its configuration dialog accepted nine valid clock and baud pairs, including the limit of 8 clocks per bit, and rejected eight invalid settings, including 10 MHz with 2 Mbaud. The core elaborated at that limit and with the default settings.

| Family | Part | LUTs | Flip-flops | Setup slack at 100 MHz |
| --- | --- | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 2,148 | 1,724 | +2.220 ns |
| Spartan-7 | `xc7s50csga324-1` | 2,148 | 1,724 | +1.868 ns |
| Kintex-7 | `xc7k70tfbv676-1` | 2,148 | 1,724 | +5.072 ns |
| Virtex-7 | `xc7vx485tffg1157-1` | 2,148 | 1,724 | +5.051 ns |
| Zynq-7000 | `xc7z020clg484-1` | 2,148 | 1,724 | +1.930 ns |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 2,049 | 1,724 | +6.235 ns |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 2,049 | 1,724 | +7.736 ns |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 2,049 | 1,724 | +7.385 ns |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 2,049 | 1,724 | +7.385 ns |

These are post-synthesis estimates of the peripheral alone. They are not routed results and make no claim about hardware behavior. Only the Artix-7 design is built for a board.
