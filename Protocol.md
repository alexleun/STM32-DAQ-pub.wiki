# UDP Protocol

Plain ASCII control commands on UDP **5000** and binary sample datagrams on UDP
**5001** (or a port chosen with `START <port>`). Full field tables, legacy
versions and examples are in
[docs/UDP_PROTOCOL.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/UDP_PROTOCOL.md).

## Network identity

| Item | Value |
|---|---|
| Board IPv4 | `192.168.1.50` default, per-board at build time (`build.cmd -BoardIp`) |
| Netmask / gateway | `255.255.255.0` / `192.168.1.1` |
| MAC | UID-derived locally administered `02:xx:xx:xx:xx:xx`, unique per board |
| Control port | UDP `5000` |
| Data port | UDP `5001` default, or `START <port>` in 1024-65535 |

## Control commands (UDP 5000)

Commands are ASCII, case-insensitive, with optional `\r\n`/`\n`.

| Command | Reply / effect |
|---|---|
| `START [<port>]` | `OK START <ip>:<port>`; starts streaming to sender on 5001 or given port. Refused while link down (`ERR LINK DOWN`) or bad port (`ERR PORT`). A new START replaces the destination. |
| `STOP` | `OK STOP`; stops streaming within one packet. |
| `STATUS` | `STATUS link=<up/down> stream=<on/off> tx=<n> skip=<n> test_skip=<n> pbuf_alloc_fail=<n> udp_send_fail=<n> link_unavailable=<n> channels=<n> rate=<hz> port=<port> clock=<role> tick=<n> fault=<none/sync-clock/acq>`; legacy `skip` preserves its original meaning and excludes separately reported `link_unavailable` |
| `HELLO` / `INFO` | Identity line + one `CH <index> <name> <unit> <scale_uv>` per channel + `CHEND` |
| `RATE <hz>` | Select trigger rate `10000`, `5000`, `2000`, `1000`. Refused while streaming (`ERR RATE BUSY`), on a slave (`ERR RATE (the master owns the rate)`), or bad value. |
| `SYNC ...` | Shared clock: `status`, `role <standalone\|master\|slave>`, `arm`, `rate <hz>` |
| `SIG ...` | PA4 generator: `status`, `on`, `off`, `wave <name>`, `freq <hz>`, `amp <counts>`, `offset <counts>`, `reset` |
| `DIO ...` | GPIOE DIO: `status`, `dir <mask>`, `out <mask>`, `set <mask>`, `clr <mask>`, `read`, `pull <down\|up\|none>`, `reset` |
| anything else | `ERR UNKNOWN` (state unchanged) |

HELLO reply shape:

```text
HELLO stm32-daq fw=1.0.0 proto=6 ch=17 frames=40 rate=10000 dio=16 board=192.168.1.51 clock=standalone up=123s
CH 0 A0 V 811
...
CH 15 VREF V 811
CH 16 TEMP raw 0
CHEND
```

The scale is the nominal µV/count (`811` = VDDA/4095 at 3.32 V); for absolute
volts apply the VREFINT ratiometric correction. The channel count and
descriptor order match the packet payload, so hosts do not hard-code a layout.
`proto=6` and `dio=16` advertise synchronous digital capture; the `CH`
descriptors still cover only the 17 analog channels.

### Shared clock commands

| Command | Reply / effect |
|---|---|
| `SYNC` / `SYNC STATUS` | `SYNC role=<r> tick=<n> latched=<n/no> epoch=<n> armed=<yes/no> rate=<hz> meas=<hz> lost=<yes/no>` |
| `SYNC ROLE <r>` | `standalone`, `master` or `slave`; stops stream, resets tick/latch/epoch and restarts acquisition |
| `SYNC ARM` | Master only: pulse SYNC at next trigger and latch tick (`OK SYNC ARM pending`) |
| `SYNC RATE <hz>` | Master/standalone changes rate; slave labels only |

### Digital I/O commands

Masks are 1-4 hex digits with optional `0x`; replies use four lowercase hex
digits. Invalid syntax/arguments return `ERR DIO` and change nothing.

| Command | Reply |
|---|---|
| `DIO` / `DIO STATUS` | `DIO dir=<d> out=<o> in=<i> pull=<p>` |
| `DIO DIR <mask>` | `OK DIO ...`; 1 = output, 0 = input |
| `DIO OUT <mask>` | `OK DIO ...`; replace 16-bit output latch |
| `DIO SET <mask>` / `DIO CLR <mask>` | `OK DIO ...`; set/clear masked latch bits |
| `DIO READ` | `DIO in=<i>` freshest 16-bit physical pin sample |
| `DIO PULL <down\|up\|none>` | `OK DIO ...`; pull for input lines only |
| `DIO RESET` | `OK DIO dir=0000 out=0000 in=<i> pull=down` |

`DIO` commands work while streaming and do not stop, restart or renumber the
sample stream. See [Digital I/O](Digital-IO).

## Data packet (protocol v6)

One UDP datagram = one 40-frame × 17-analog-channel block plus a 40-word DIO
trailer, little-endian.

| Version | Analog channels | Frames | Payload | Datagram |
|---|---:|---:|---:|---:|
| 6 (current) | 17 + 16 DIO bits/frame | 40 | 1440 B (1360 analog + 80 DIO) | 1472 B |
| 5 (legacy) | 17 | 40 | 1360 B | 1392 B |
| 4 (legacy) | 17 | 40 | 1360 B | 1388 B |
| 3 (legacy) | 11 | 64 | 1408 B | 1436 B |
| 2 (legacy) | 8 | 64 | 1024 B | 1052 B |
| 1 (legacy) | 5 | 64 | 640 B | 668 B |

All fit below the Ethernet MTU, so there is no IP fragmentation (v6 is the
maximum single UDP payload under a 1500-byte IPv4 MTU; there is no margin for
IP options or reduced-MTU encapsulation). Hosts should read `version`,
`header_len`, `channels` and `frames` from each header rather than assuming a
fixed layout. The shipped host and tools accept versions 1 to 6 and require
the datagram length to equal `header_len + payload_bytes` exactly (truncated
and oversized/trailing-byte datagrams are rejected); a parser written only for
v5 must add the DIO trailer.

### Header

| Offset | Size | Field | Notes |
|---:|---:|---|---|
| 0 | 4 | `magic` | `DAQ1` |
| 4 | 1 | `version` | 6 current; 5/4/3/2/1 legacy |
| 5 | 1 | `header_len` | 32 for v5/v6, 28 for v1-v4 |
| 6 | 2 | `flags` | bit 0 stream active, bit 1 tick valid, bits 2-3 role (0 standalone, 1 master, 2 slave) |
| 8 | 4 | `sequence` | increments per transmitted packet |
| 12 | 4 | `timestamp_ms` | board uptime when block published |
| 16 | 4 | `sample_rate_hz` | per-channel rate |
| 20 | 2 | `channels` | analog channels: 17 (v4/v5/v6), 11 (v3), 8 (v2), 5 (v1) |
| 22 | 2 | `frames` | 40 (v4/v5/v6) or 64 (v1-v3) |
| 24 | 2 | `payload_bytes` | v6: `frames × (channels + 1) × 2`; v1-v5: `frames × channels × 2` |
| 26 | 2 | `crc16` | CRC-16/CCITT-FALSE over payload |
| 28 | 4 | `sync_tick` | v5/v6: trigger count of block's last frame |
| 28/32 | n | payload | frame-major interleaved `uint16` samples (+ v6 DIO trailer) |

### Payload and CRC

Versions 4/5/6 analog channel order:

```text
A0, A1, A2, A3, A4, A5, A6, A7, A8, A9, A10, A11, A12, A13, A14, VREFINT, temperature
```

Frame-major: frame 0 all channels, frame 1 all channels, etc.; each sample is
a right-aligned unsigned 12-bit count stored as `uint16`.

Version 6 appends 40 little-endian `uint16` DIO words after the 1360-byte
analog payload (80 bytes, total 1440). Trailer word i is the DIO state of frame
i, bit N = DIO<N>/PE<N>, sampled at the same trigger instant as the analog
frame. The trailer follows the analog payload, not the per-frame interleave.

CRC is **CRC-16/CCITT-FALSE**: polynomial `0x1021`, initial `0xFFFF`, no
reflection, no final XOR, over the full payload (`payload_bytes` bytes; all 1440
bytes in v6, including the DIO trailer).

### Tick semantics and rates

`sync_tick` is the trigger count of the block's **last** frame; its first
frame is `sync_tick - frames + 1`. Consecutive blocks differ by `frames`.
The 32-bit counter is free-running (wraps after ~119 h at 10 kHz) and is not
reset by `SYNC`; map a slave onto the master axis with
`tick + offset (mod 2^32)` where `offset = master_tick - slave_tick`. The host
also detects `sync_tick` discontinuities as acquisition-timeline events
separate from the UDP sequence-gap `lost` counter, handling 32-bit wraparound,
explicit restarts and unknown cases distinctly (v0.2.1).

- Trigger: 10 kHz default; `RATE` selects 10000/5000/2000/1000 Hz.
- Block rate = rate / 40 (250/s at 10 kHz); 17 analog channels = 170 kSPS aggregate.
- Payload bandwidth at 10 kHz (v6): 1440 × 250 = 360 KB/s.

## Host tools

```bat
python tools\udp_receiver.py --seconds 10
python tools\udp_receiver.py --seconds 10 --csv capture.csv
python tools\udp_receiver.py --board 192.168.1.51 --data-port 5002 --seconds 10
```

The receiver sends `HELLO` first and labels channels from the board metadata,
falling back to a built-in layout for older firmware. It validates the v6 DIO
trailer and prints the latest DIO word; a single initial sequence gap is normal
during ARP resolution. For Python code, see [Programming](Programming) and
`stm32daq.protocol`.
