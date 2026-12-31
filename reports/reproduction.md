# Modbus RTU reproducibility

Version 1.0.0. The checks below ran on 31 December 2026 with QuestaSim 10.7c, Vivado and Vitis 2023.2 and Python 3.11.1 on 64-bit Windows, from a fresh clone of the sources.

| Check | Result |
| --- | --- |
| Questa regression, board and host benches | All six passed with zero errors and warnings. Merged code coverage by file was 92.29%, the same as on 29 December. |
| Vivado XSim regression | The same six benches passed with the same case counts. |
| Fault injection | Twelve of twelve faulty RTL copies were rejected. See the [verification report](verification.md#fault-detection). |
| Native FPGA build | Timing met. LUT, flip-flop, net and slack figures were identical to the 29 December build. |
| MicroBlaze FPGA build | Timing met. The complete design used 10 fewer LUTs than the 29 December build and placed differently. See [timing](timing.md). |
| MicroBlaze firmware simulation | Passed in XSim with the ELF of the board-tested image. |
| Routed pin check | Passed on both designs. |

The [board tests](validation.md) used the images from these builds.

## Input fingerprints

For each group, sort the file paths relative to the package root, using forward slashes and ordinal order. For each file, feed the UTF-8 path, one zero byte and the file bytes with CRLF converted to LF into a single SHA-256 digest.

| Input group | Files | SHA-256 |
| --- | ---: | --- |
| `rtl` | 4 | `3aef691973a07f1e2a83e819472bc8f07b317e544a8c73ea1bff2423745ec01e` |
| `rtl`, `sim`, `tb` | 13 | `739a71b7c69f15d8ca5bc77efcc133da97f64e8854597aed391c1a0de54ba5b1` |
| `build`, `examples`, `rtl`, `sim`, `sw`, `tb` | 32 | `1d0b362395ff256dafb54206e0026d529716dbd203d23ad92e067a8a0edcacd5` |
| `ip` | 6 | `ebc7291f31e70d82f17b5c97e961dd3b445ddc06d7606919d7a8aeaddaa4b64d` |

The board record `nexys_a7_20261231.csv` has the SHA-256 digest `cde270983be5349a186538d109cde6634546e4b236d0ec28b45171656751ff67`.

## IP Catalog package

The IP carries byte copies of the VHDL in `rtl/`. The packager stops if they differ. Its catalog entry was instantiated and synthesized out of context for one part in each listed family, with default table sizes.

| Family | Part | LUTs | Flip-flops | Setup slack at 100 MHz |
| --- | --- | ---: | ---: | ---: |
| Artix-7 | `xc7a100tcsg324-1` | 2,100 | 1,704 | +2.220 ns |
| Spartan-7 | `xc7s50csga324-1` | 2,100 | 1,704 | +1.868 ns |
| Kintex-7 | `xc7k70tfbv676-1` | 2,100 | 1,704 | +5.072 ns |
| Virtex-7 | `xc7vx485tffg1157-1` | 2,100 | 1,704 | +5.051 ns |
| Zynq-7000 | `xc7z020clg484-1` | 2,100 | 1,704 | +1.930 ns |
| Kintex UltraScale | `xcku025-ffva1156-1-c` | 1,999 | 1,704 | +6.235 ns |
| Kintex UltraScale+ | `xcku3p-ffvb676-2-e` | 1,999 | 1,704 | +7.736 ns |
| Artix UltraScale+ | `xcau20p-ffvb676-1-e` | 1,999 | 1,704 | +7.385 ns |
| Zynq UltraScale+ | `xczu3eg-sbva484-1-e` | 1,999 | 1,704 | +7.385 ns |

These are post-synthesis estimates of the peripheral alone. They are not routed results and make no claim about hardware behavior. Only the Artix-7 design is built for a board.
