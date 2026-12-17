# Digital I/O (DIO0-DIO15)

GPIOE is exposed as one **16-bit digital I/O port**. Every line is individually
selectable as an input or push-pull output, and the port is controllable from
UDP, the serial console, the Python API and the window.

- **DIO0-DIO15 = PE0-PE15** (mask bit 0 = PE0, bit 15 = PE15).
- **3.3 V CMOS only** — do not apply 5 V. No on-board level shifting.
- **Boot/reset:** all 16 lines are inputs with internal pull-down; output latch
  is zero; no pin drives externally. State does not persist across reset.
- Changing direction does not change the output latch; switching a line to
  output drives its current latch bit immediately.
- `in` is a fresh sample of the physical pins, including outputs read back from
  the pad. Inputs can use internal pull-down (default), pull-up or no pull;
  pulls affect inputs only.
- Internal pulls are weak (~40 kΩ); add external termination for long or noisy
  leads.

## Header locations

From UM1974 Rev 11 Tables 19 and 21 for NUCLEO-F746ZG:

| Line | MCU pin | Zio/Arduino header | ST morpho header |
|---|---|---|---|
| DIO0 | PE0 | CN10 pin 33 (D34) | CN12 pin 64 |
| DIO1 | PE1 | — | CN11 pin 61 |
| DIO2 | PE2 | CN10 pin 25 (D31) or CN9 pin 14 (D56) | CN11 pin 46 |
| DIO3 | PE3 | CN9 pin 22 (D60) | CN11 pin 47 |
| DIO4 | PE4 | CN9 pin 16 (D57) | CN11 pin 48 |
| DIO5 | PE5 | CN9 pin 18 (D58) | CN11 pin 50 |
| DIO6 | PE6 | CN9 pin 20 (D59) | CN11 pin 62 |
| DIO7 | PE7 | CN10 pin 20 (D41) | CN12 pin 44 |
| DIO8 | PE8 | CN10 pin 18 (D42) | CN12 pin 40 |
| DIO9 | PE9 | CN7 pin 4 (D6) | CN12 pin 52 |
| DIO10 | PE10 | CN10 pin 24 (D40) | CN12 pin 47 |
| DIO11 | PE11 | CN7 pin 6 (D5) | CN12 pin 56 |
| DIO12 | PE12 | CN10 pin 26 (D39) | CN12 pin 49 |
| DIO13 | PE13 | CN7 pin 10 (D3) | CN12 pin 55 |
| DIO14 | PE14 | CN10 pin 28 (D38) | CN12 pin 51 |
| DIO15 | PE15 | CN10 pin 30 (D37) | CN12 pin 53 |

PE2 is wired to both CN9 pin 14 and CN10 pin 25 — use only one at a time.
Ground: CN8 pins 11/13, CN10 pins 5/17/22/27; +3V3: CN8 pin 7.

## Commands (UDP port 5000 and serial console)

Masks are 1-4 hex digits with optional `0x` prefix; replies use four lowercase
hex digits.

| Command | Reply | Effect |
|---|---|---|
| `DIO` / `DIO STATUS` | `DIO dir=<d> out=<o> in=<i> pull=<p>` | Query state |
| `DIO DIR <mask>` | `OK DIO ...` | 1 = output, 0 = input |
| `DIO OUT <mask>` | `OK DIO ...` | Replace whole output latch |
| `DIO SET <mask>` / `DIO CLR <mask>` | `OK DIO ...` | Set/clear masked latch bits |
| `DIO READ` | `DIO in=<i>` | Sample all 16 pins |
| `DIO PULL <down\|up\|none>` | `OK DIO ...` | Input pull mode |
| `DIO RESET` | `OK DIO dir=0000 out=0000 in=<i> pull=down` | Safe state |

Any invalid command, mask or pull value returns `ERR DIO` and leaves direction,
latch and pull unchanged. `DIO` commands are accepted while streaming and do
not disturb the sample stream; `DIO READ` returns an on-demand pin sample.

## Synchronous capture (protocol v6)

Protocol v6 samples all 16 DIO pins on every 10 kHz acquisition trigger and
sends them in the same block as the analog samples: after the 1360-byte analog
payload comes an 80-byte trailer of 40 little-endian `uint16` words, one per
frame, bit N = DIO<N>/PE<N>. The CRC covers all 1440 payload bytes (1472-byte
datagram), and `HELLO` reports `proto=6` and `dio=16`. The sampled word reflects
the physical pin level, including output readback and input pulls.

Host side:

- `SampleBlock.dio` is a tuple of 40 16-bit words for v6 (`None` for v1-v5).
- A v6 recording appends a `DIO` CSV column (four lowercase hex digits) after
  the selected analog columns and adds `dio={bits:16, pins:"PE0-PE15",
  column:"DIO", encoding:"hex4"}` to `meta.json`; v4/v5 files are unchanged.
- The main window has a **Digital inputs** dock showing D0-D15 and the hex DIO
  word from the active board's latest frame, restorable from **View**; legacy
  streams report synchronous capture as unavailable.
- The simulator emits v6 DIO words reflecting its modeled outputs and injected
  inputs; `tools/udp_receiver.py` validates the trailer and prints `last DIO`.

Example:

```text
DIO OUT 0001
OK DIO dir=0000 out=0001 in=0001 pull=down
DIO DIR 0001
OK DIO dir=0001 out=0001 in=0001 pull=down
DIO PULL up
OK DIO dir=0001 out=0001 in=ffff pull=up
DIO READ
DIO in=ffff
DIO OUT 10000
ERR DIO
```

The serial `help` lists the `dio` commands and detailed `status` includes a
`dio    : dir=... out=... in=... pull=...` line.

## Host window and CLI

- **Tools → Digital I/O...** opens a modeless dialog showing DIO0-DIO15 rows
  with direction, output latch and pin level, plus pull selector, **Read**,
  **Reset**, **Apply** and **Close**. It follows the active board tab; board
  errors stay in the dialog and refresh the displayed state. Apply writes the
  output latch before the direction mask.
- **Status bar** shows the active board's state continuously:
  `dio dir=0000 out=0000 in=0000 pull=down` (updates on polling and
  immediately after dialog changes; `dio=-` when unavailable).
- **Console / CLI** share the same grammar:

```bat
daq dio --board 192.168.1.50
daq dio --board 192.168.1.50 dir 0001
daq dio --board 192.168.1.50 out 0001
daq dio --board 192.168.1.50 set 0004
daq dio --board 192.168.1.50 clr 0001
daq dio --board 192.168.1.50 read
daq dio --board 192.168.1.50 pull up
daq dio --board 192.168.1.50 reset
```

Python API:

```python
from stm32daq.client import DaqClient, DaqError

client = DaqClient("192.168.1.50")
state = client.dio_status()          # DioState(direction, output, pins, pull)
client.dio_dir(0x0001)               # DIO0 output, others input
client.dio_out(0x0001)               # DIO0 high
client.dio_set(0x0004)               # latch bit 2 high
client.dio_clr(0x0001)               # latch bit 0 low
pins = client.dio_read()             # 16-bit pin sample
client.dio_pull("up")                # down / up / none
client.dio_reset()
```

`client.dio("...")` accepts raw arguments and raises `DaqError("ERR DIO")` on
refusal. The simulator models the port for demo mode and tests
(`Simulator.set_dio_inputs(mask, value)` injects external levels).

## Bench verification notes

- Boot/reset: `dir=0000 out=0000 in=0000 pull=down` on both boards.
- Loopback DIO0 (PE0, CN10-33) → DIO8 (PE8, CN10-18) on DAQ-01: DIO0 output
  high gave `in=0101`; driving low gave `in=0000`; reversed roles DIO8 output
  drove DIO0. Floating inputs followed `PULL up` (`ffff`) and `PULL down`
  (`0000`).
- 10 s stream while toggling `OUT`/`DIR`/`PULL`/`READ` every 20 ms: 2,499
  packets, 0 invalid, 0 sequence gaps, 0 board drops.
- Synchronous v6 loopback (PE0→PE8, 2026-12-17): toggling `DIO OUT` while
  streaming produced clean `0000`/`0101` DIO runs in the recorded CSV at
  contiguous ticks, with 0 invalid packets and 0 drops; see the archived
  `add-sync-digital-capture` change for details.

Related specs: `openspec/specs/daq-digital-io/spec.md` and the DIO/streaming
additions to `daq-acquisition`, `daq-streaming`, `daq-capture-session` and
`daq-host-app`.
