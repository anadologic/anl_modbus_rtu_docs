# AXI4-Lite programming guide

anl_modbus_rtu_slave_axil instantiates the [native server](native.md) and owns all four tables. Hardware checks RTU requests, controls RS-485 direction and transmits responses even when software is idle. The processor supplies input data and consumes remote writes.

## Bus contract

Use the native generics plus `C_S_AXI_ADDR_WIDTH` from 12 to 32 (default 12) and `C_S_AXI_DATA_WIDTH` fixed at 32. Connect the AXI clock to `s_axi_aclk`, specify its frequency in `C_CLK_FREQ` and use synchronous active-low `s_axi_aresetn`. Reset cancels incomplete bus operations, clears the tables and IRQ state, and disables the receiver. The serial pins have the same polarity and timing as the native core.

Map a 4 KiB aperture and present **local byte offsets**. If more than 12 address bits reach this slave, the upper bits must be zero. Each read or write can have one outstanding response. Address and write data can arrive independently in either order. Responses stay stable until the master accepts them. Read and write traffic can overlap. A read captured on the same edge as a write sees the old data.

Use aligned 32-bit accesses. WSTRB selects bytes, reserved bits read zero and writes ignore reserved bits. PROT is unused. Invalid offsets, misalignment, writes to read-only words and illegal configuration writes return SLVERR (`10`). Other transfers return OKAY (`00`). Invalid reads return zero.

## Register map

| Offset | Name | Access | Reset | Definition |
| --- | --- | --- | --- | --- |
| 0x000 | CONTROL | RW | 0x04 | Bit 0 enables the server. Bits 2:1 select 0 for 8N2, 1 for 8O1, 2 for 8E1 or 3 for 8N1. |
| 0x004 | UNIT | RW | 1 | Bits 7:0 accept 1 to 247 while disabled. |
| 0x008 | PERIOD | RW | 5208 by default | Bits 19:0 are clocks per bit, 8 to 1048575 while disabled. Zero is invalid here. |
| 0x00C | STATUS | RO | 0 | Bit 0 receiver ready, bit 1 DE active |
| 0x010 | MASK | RW | 0 | Bits 7:0 individually enable events on IRQ. |
| 0x014 | PENDING | RW1C | 0 | Sticky events in bits 7:0. Write a one to acknowledge each selected bit. |
| 0x018 | SIZE | RO | 0x00200010 | Bits 31:16 count bits per bit table. Bits 15:0 count words per register table. |
| 0x01C | ID | RO | 0x4D425301 | MBS, map revision 1 |
| 0x200 | COILS | RO | 0 | Packed remote-controlled bits |
| 0x400 | DISCRETE | RW | 0 | Packed software-supplied bits |
| 0x600 | HOLDING | RO | 0 | Remote-controlled words |
| 0x800 | INPUT | RW | 0 | Software-supplied words |

Each table uses 16 bits per 32-bit word, with a **4-byte stride**. A word at index `i` is at `base + 4*i`. Bit `b` is at `base + 4*(b/16)`, mask `1 << (b%16)`. For example coil 20 is bit 4 at 0x204 and input register 3 is at 0x80C. Only the configured entries exist. The upper 16 bits of each table word read zero.

## Startup and IRQ handling

1. Read ID and SIZE. Stop host traffic and allow any active reply to finish before reconfiguration.
2. Mask interrupts and clear CONTROL bit 0. Changing the format while leaving the enabled bit set returns SLVERR. Disabling preserves table contents and pending events.
3. Write UNIT and PERIOD. Compute the period with integer rounding as `(clock_hz + baud/2) / baud`. Initialize DISCRETE and INPUT.
4. Register the handler, acknowledge stale flags, set MASK, then write CONTROL with the format and enable bit. For 8E1 write 0x05. Allow a complete silent interval before sending a request.
5. For a level-sensitive, active-high interrupt, read PENDING and write the handled bits back. An event arriving on the clearing edge wins. IRQ stays high while any enabled event remains pending.

Bit assignments match the [native events](native.md#events). Masking only affects the IRQ line. The flags record occurrences and repeated events can coalesce. Use polling with MASK set to zero if interrupts are unnecessary. Software must coordinate multiword changes if a remote reader needs to see an entire software update atomically. Each remote read snapshots the table on acceptance.

The C driver guide has complete examples. The portable C header and driver use aligned, volatile MMIO. Use an uncached device mapping. `rtu_init` returns zero on success, -1 on invalid arguments, -2 on ID mismatch and -3 on configuration readback mismatch. `rtu_ack` reads and clears **all** observed flags, including masked ones. The MicroBlaze application connects interrupt input 0 to the AXI interrupt controller, enables all eight events and mirrors write data to LEDs and input registers.
