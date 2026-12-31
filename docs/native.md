# Native Modbus RTU slave

Use anl_modbus_rtu_slave for a single server on a half-duplex bus. The host initiates each transaction. The core includes its own UART, RTU timing, CRC, request checks, storage and response logic. The Nexys example connects directly to a transceiver.

## Generics

| Name | Default | Meaning |
| --- | ---: | --- |
| `C_CLK_FREQ` | 100000000 | Clock in Hz, 1000000 through 500000000. Set it to the actual clock. This arithmetic range does not guarantee timing closure. |
| `C_SYNC_STAGES` | 2 | Receiver synchronizer length, at least two |
| `C_BAUD_RATE` | 19200 | Default baud rate, rounded to the nearest whole number of clocks per bit |
| `C_REG_COUNT` | 16 | 1 to 128 words in **each** register table |
| `C_BIT_WORDS` | 2 | 1 to 128 groups of 16 bits in **each** bit table |

The default divider and each override must be in the range 8 to 1,048,575 clocks per bit. Check the bit-rate error for the chosen clock and the peer. The effective baud rate is `C_CLK_FREQ / divider`. The storage, shadow copy and read multiplexer scale with table depth. Recheck implementation timing after changing it.

## Pins and timing

All logic uses the rising edge of `clk`. Apply active-low synchronous `rstn` for at least one rising edge. Reset clears coils and holding registers, aborts traffic, returns TX high and drops DE. Only `rx_i` has an internal synchronizer. Supply all local controls and table inputs in the core clock domain.

| Port | Direction | Contract |
| --- | --- | --- |
| `enable_i` | In | Defaults high. Disable to abandon a partial frame or change configuration. Committed tables survive disable. |
| `unit_id_i[7:0]` | In | 1 through 247, default 1. Other values inhibit the core. Address zero on the wire is broadcast. |
| `clk_per_bit_i[19:0]` | In | Zero selects the generic baud rate. Values 1 through 7 inhibit the core. |
| `parity_i[1:0]` | In | `10` even, one stop (default), `01` odd, one stop, `00` no parity, two stops, `11` no parity, one stop (compatibility mode) |
| `discrete_i`, `input_i` | In | Discrete inputs and input registers for the remote host to read |
| `coils_o`, `holding_o` | Out | Current coil and holding values written by the host |
| `events_o[7:0]` | Out | One-clock pulses. More than one bit can assert together. |
| `ready_o` | Out | Receiver armed and between frames. This status can pulse briefly at a frame boundary. Use the event pulses for transaction completion. |
| `rx_i`, `tx_o` | In, out | Logic-level serial data. Idle high, start low, eight data bits LSB first. |
| `de_o`, `re_n_o` | Out | Both high during drive, both low during receive. Wire to DE and active-low receiver enable respectively. |

Hold settings constant while enabled. To change a running configuration, stop host traffic, wait for any reply to finish, deassert enable for at least two clocks, set the new values and enable again. The registered enable takes effect after a clock. After reset, disable or a response the receiver waits for a fresh idle interval. Keep RX high when disconnected.

The receiver checks the start at the half-bit point and samples each bit once. It includes the remaining half of the last stop bit in the gap timer. At the rounded 19,200 divider and slower, a gap **greater than** 1.5 characters and **less than** 3.5 invalidates a frame. At 3.5 or more, a new frame can begin. A character is 11 bits, or 10 in 8N1 compatibility mode. Faster configurations use 750 µs and 1,750 µs. These thresholds follow the [Modbus serial line guide, section 2.5.1](https://www.modbus.org/file/secure/modbusoverserial.pdf). Use even parity or two stop bits with no parity for interoperable 11-bit framing.

The gap timer counts only idle time on the line. After a low stop bit or a break it starts on the first high clock. After a false start, a low pulse shorter than half a bit, it starts at the end of the pulse. A longer pulse is received as a character, so the gap starts after its stop bit. In every case the next request is accepted after a complete 3.5-character gap and the damaged one is discarded.

The transmitter raises DE after accepting the complete frame. TX remains idle for at least one bit time before the first start bit. DE stays asserted through the entire last stop bit and drops one clock after the serial engine completes. The receiver ignores TX loopback while driving. The design assumes a single initiating host and provides no bus arbitration.

## Tables and function codes

All addresses are zero-based PDU addresses. Word 0 occupies bits 15 downto 0, word 1 occupies bits 31 downto 16, and bit 0 occupies vector bit 0. The wire sends register high bytes first, coil bits in ascending order starting at bit 0, and CRC low byte first. Read replies snapshot the table at request acceptance. Multi-object writes stage all data, then update the full table on one clock edge after validation.

| Hex function | Operation | Maximum in one request |
| --- | --- | ---: |
| 01 / 02 | Read coils / discrete inputs | 2,000 bits |
| 03 / 04 | Read holding / input registers | 125 words |
| 05 | Write a single coil with FF00 or 0000 | 1 bit |
| 06 | Write a single holding register | 1 word |
| 0F | Write multiple coils | 1,968 bits |
| 10 | Write multiple holding registers | 123 words |

The complete range must also fit the configured table. See the [Modbus application protocol, sections 6 and 7](https://www.modbus.org/file/secure/modbusprotocolspecification.pdf). For a valid addressed RTU frame, the exception response contains the function with bit 7 set and one code. Code 01 denotes an unsupported function, 02 an address outside a table and 03 a bad quantity, length, byte count or value. Address zero commits valid writes silently. Foreign addresses, broadcast reads and invalid broadcasts produce no reply. Damaged frames never update the tables or trigger a reply.

## Events

| Bit | Mask | Meaning |
| ---: | --- | --- |
| 0 | 01 | Accepted a valid addressed request |
| 1 | 02 | Committed a write, including a broadcast |
| 2 | 04 | Accepted a broadcast write |
| 3 | 08 | Started processing an exception reply |
| 4 | 10 | Failed CRC-16/MODBUS validation |
| 5 | 20 | False start, parity or stop-bit error |
| 6 | 40 | Inter-character gap violation or frame outside 4 through 256 bytes |
| 7 | 80 | Finished an addressed reply, including an exception |

Line and framing checks precede CRC and address filtering. Error events can therefore reflect other traffic on the same bus. For a valid addressed write the event sequence is `03` at commit, followed by `80` when TX completes. A valid broadcast write produces `06` only. The [AXI wrapper](axil.md) latches these pulses.
