# Host Application

The Windows host application has a PySide6 window and a command-line interface
built on one standard-library-only core. The full manual is
[docs/HOST_APP.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/HOST_APP.md).

## Install and run

```bat
python -m pip install -e host            :: core/CLI/tests, no Qt
python -m pip install -e "host[gui]"     :: add the PySide6 window
daq ui
```

Packaging (portable folder + ZIP):

```bat
python host\packaging\build.py
```

Output is `dist\STM32-DAQ-0.2.2-win64\` with `STM32-DAQ.exe`, `daq.exe`,
`README.txt` and docs (`HOST_APP.md`, `GUI_PERFORMANCE.md`,
`NETWORK_TROUBLESHOOTING.md`). `Demo` in the toolbar runs the in-process simulator, so
the UI works without hardware.

## Window overview

- **Channel list** with per-board **View** (show/hide in trend and values) and
  **Log** (include in recordings) checkboxes, persisted per board address.
- **Live trend** (last 5 s, peak-preserving min/max downsampling with the full
  50,000-frame history retained in a mirrored no-copy ring, wheel zoom, drag
  pan, cursor readout); hidden/unchanged curves skip redundant updates, and a
  manual view that scrolls out of live data automatically resumes follow.
  Pause freezes display while acquisition/recording continue. See
  [GUI performance](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/GUI_PERFORMANCE.md)
  for the before/after benchmark matrix.
- **Numeric values** panel with default ratiometric voltage, optional
  per-channel scaling/unit/decimals, and temperature in °C with a persisted
  offset.
- **Digital inputs** dock showing D0-D15 and the 4-digit hex DIO word from the
  active board's latest v6 frame; follows board switches, reports unavailable
  for legacy v4/v5 streams, and is restorable from **View**.
- **Console** pane running the same interpreter commands as the CLI; hide and
  restore panels from **View**.
- **Recording** to CSV + `meta.json` + `events.log`, with marker text and
  projected size; captures only the channels selected for logging.
- **Multi-board** tabs, plus **View → Layout → Tabs / Grid / Overlay**:
  Grid scales with board count and supports 1-8 columns/draggable dividers;
  Overlay plots one selected channel across boards.
- **Clock** menu: per-board `Standalone / Master / Slave`, `Arm sync` and
  clock-fault warning; offsets appear in the status bar and `meta.json`.
- **Tools** menu: channel scaling, temperature offset, PA4 signal generator,
  and a modeless **Digital I/O** dialog for DIO0-DIO15.
- **Status bar** (`pps`, `lost`, `gap`, `invalid`, `skip`, `rate`, `clock`,
  `offset`, `dio`, `vref`, `temp`, `phy`, `rec`) always shows the active
  board's state. `lost` is the UDP sequence-gap count; `gap` shows
  `sync_tick` acquisition-timeline discontinuities (`+?N` = unknown) with
  missing frames/restarts in its tooltip.

Capture files: a session folder contains `data.csv`, `meta.json` (data
dictionary: channel names, units, logged flags, firmware, wall-clock anchor,
clock metadata) and `events.log`. Keep `meta.json` with the CSV; CSV columns
are `time_s, sequence, frame, tick,` then logged channels in `HELLO` order.
For protocol v6 a `DIO` column is appended as four lowercase hex digits, and
`meta.json` adds `dio={bits:16, pins:"PE0-PE15", column:"DIO", encoding:"hex4"}`;
v4/v5 captures keep their existing columns and metadata. `meta.json` `counts`
also includes additive `sync_gaps`, `missing_frames`, `timeline_unknown` and
`timeline_restarts`, with corresponding timeline events in `events.log`.

### Known limitations (v0.2.2; firmware unchanged from v0.2.1)

- **V6-01 conditional data-alignment risk:** an ignored/delayed ADC `SWSTART`
  can shift analog/DIO frames without the existing duplicate-half `ADC sync`
  fault; see the repository's `docs/V6_ALIGNMENT_INVESTIGATION.md`. Normal
  36 MHz bench captures are clean; no acquisition-core change was made in
  v0.2.1 and the firmware is unchanged in v0.2.2.
- **UART RX pacing:** the serial console's single-byte interrupt RX with
  blocking echo can drop characters on very fast unpaced scripted writes;
  send at normal terminal pace or pace automated commands (~2 ms/char).
  UDP streaming and recording are unaffected.

## Shared clock and multi-board

Two boards wired CLK/SYNC/GND can sample on the same instants:

1. Set one board to **Clock → Master** and the other to **Clock → Slave**
   (role change stops/restarts acquisition and resets the tick).
2. Press **Clock → Arm sync**. The host commands the master to pulse SYNC at
   its next trigger, reads all latched trigger counts and computes
   `offset = master_tick - slave_tick`.
3. Status shows `clock=<role> tick=<n>` and `offset=<n>`. With a shared clock,
   each v5/v6 CSV has a `tick` column; adding `offset_ticks` maps a slave row
   onto the master axis.

A slave losing CLK shows a red `clock=` chip, its tab gains `!` and the
console reports `FAULT: SYNC CLOCK`; other boards keep running. Reconnect the
wire and reset the board to clear the fault.

## Signal generator and Digital I/O in the UI

- **Tools → Signal generator**: choose `sine`, `triangle`, `ramp`, `square`,
  `saw`, `dc`; set frequency (1 Hz-10 kHz), amplitude (counts, also shown in
  nominal V) and offset; tick **Output on** and **Apply**. Board errors are
  shown without closing. Output is off after reset.
- **Tools → Digital I/O**: modeless dialog showing DIO0-DIO15 direction,
  output latch and pin level, with input pull (`down`/`up`/`none`), **Read**,
  **Reset**, **Apply** and **Close**. It follows the active board tab, and
  board errors leave it open with refreshed state.
- **Status bar `dio`**: active board's `dio dir=... out=... in=... pull=...`,
  updated by polling and immediately after dialog changes; `dio=-` when no
  board or old firmware. The configuration status bar is separate from the
  **Digital inputs** dock, which shows the synchronous v6 stream samples.

## CLI reference

All commands accept `--board`, `--port` and `--data-port`.

| Command | Purpose |
|---|---|
| `daq info` | identity, firmware, channel list, link/stream state and full board STATUS counters |
| `daq check --seconds N` | per-channel min/avg/max/std and ratiometric volts |
| `daq monitor [--seconds N]` | live packet/frame counters every 2 s |
| `daq capture --seconds N` | record a session; `--out`, `--run-name`, `--operator`, `--note`, `--channels A0,A2` |
| `daq rate --hz N` | set trigger rate (10000/5000/2000/1000) |
| `daq sync [status\|role <r>\|arm\|rate <hz>]` | shared clock role, arming and latch |
| `daq sig [args]` | PA4 generator (`on`, `off`, `wave`, `freq`, `amp`, `offset`, `reset`) |
| `daq dio [args]` | GPIOE DIO (`status`, `dir`, `out`, `set`, `clr`, `read`, `pull`, `reset`) |
| `daq ui` | open the window |

```bat
daq info --board 192.168.1.51
daq check --board 192.168.1.51 --seconds 3
daq capture --board 192.168.1.51 --seconds 60 --out D:\runs --run-name pump-test
daq dio --board 192.168.1.51
daq dio --board 192.168.1.51 dir 0001
daq dio --board 192.168.1.51 out 0001
daq dio --board 192.168.1.51 read
```

Exit codes: `0` success, `1` board unreachable/data invalid, `2` GUI
requested but Qt missing. `daq capture` and the window share a PID lock so
only one process owns UDP data ports. Capture a second board with
`--data-port 5002`, or connect multiple boards in one window (ports allocated
from 5001 up to 5010).

## Network check

`Scan` opens the network dialog: adapter list, board scan of the /24, editable
static-IP command (any free address in the board's `/24`) and firewall rule
guidance:

1. Connect a board directly with an Ethernet cable (no DHCP).
2. Set the wired adapter to any free address in `192.168.1.0/24`, for example
   `192.168.1.102/24` or `192.168.1.106/24` (`host-ip.cmd` or the dialog).
3. Allow inbound UDP 5001-5010 for the **real** Python process image (one rule
   covers all boards). On Windows a venv's `.venv\Scripts\python.exe` is a
   redirector: the firewall rule must target the base interpreter
   (`sys._base_executable`, e.g. `C:\Python311\python.exe`). The dialog's
   firewall command now generates that path.
4. Scan, connect, start; status shows `phy=up` and packet rate.

The dialog separates three common failures: no reply at all, control replies
but no data (firewall), and host adapter on the wrong subnet. See
[docs/NETWORK_TROUBLESHOOTING.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/NETWORK_TROUBLESHOOTING.md)
for the step-by-step guide, `daq info`/`daq monitor` diagnostics, and the venv
firewall fix.

## Regenerate documentation screenshots

From the demo simulator:

```bat
python host\scripts\screenshot.py docs\images\host-app.png
python host\scripts\screenshot_grid.py docs\images\host-app-grid.png
python host\scripts\screenshot_signal.py docs\images\signal-generator.png
python host\scripts\screenshot_dio.py docs\images\digital-io.png
```
