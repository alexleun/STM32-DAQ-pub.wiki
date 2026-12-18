# Firmware

The firmware is bare-metal C11 using ST HAL and CubeMX-generated init code.
Application logic lives under `App/`; hardware configuration lives in
`DAQBoard.ioc` and is generated into `Core/`, `LWIP/` and `Middlewares/` by
CubeMX.

## Data flow

```text
TIM2 10 kHz update ISR (priority 4)
        │  writes ADC_CR2_SWSTART to ADC3 then ADC1
        ▼
ADC1 8 ranks ──► DMA2 Stream 0 (priority 5) ─┐
ADC3 9 ranks ──► DMA2 Stream 1 (priority 5) ─┤
                                             ▼
                     pair + merge into one 17-channel frame
                                             │
                                             ▼
                    32-block SPSC ring (drop-newest)
                                             │
                                             ▼
       App_Loop() drains up to 4 blocks ──► 32-byte v6 header + 1440 B payload
                                             │
                                             ▼
                                UDP / LwIP (NO_SYS=1) / LAN8742A
```

Each block is **40 frames × 17 analog channels × uint16 = 1360 B** plus a
version-6 **80-byte DIO trailer** (40 little-endian `uint16` words, one per
frame); the 32-byte header brings the datagram to **1472 B**. A ring overflow
discards the newest block and increments `dropped`; the producer never moves
the consumer index.

## Application modules

| File | Responsibility |
|---|---|
| `App/Src/app.c` | `App_Init()` start-up order, cooperative `App_Loop()`, printf retarget |
| `App/Src/acq.c` | Trigger source, ADC DMA callbacks, pair/merge/unrolled channel map, ring publication, fault detection |
| `App/Src/acq_ring.c` | Lock-free single-producer/single-consumer ring |
| `App/Src/clock_sync.c` | Clock roles, free-running 32-bit trigger tick, CLK PWM, SYNC pulse/latch, EXTI triggers, clock-loss fault |
| `App/Src/net_udp.c` | UDP control plane (`udp_recv_cb`), v6 data packet builder/CRC, HELLO builder, stats |
| `App/Src/sig_gen.c` | PA4 DAC table + TIM6/DMA waveform generator and `SIG` command parser |
| `App/Src/dio.c` | GPIOE 16-bit digital I/O, safe state, pin sampling and `DIO` command parser |
| `App/Src/ui.c` | LED state machine, serial banner/dashboard, line-based console, B1 handling, `USART3_IRQHandler` |
| `App/Inc/*.h` | Public module APIs (`App_*`, `Acq_*`, `ClockSync_*`, `Net_*`, `SigGen_*`, `Dio_*`, `UI_*`) |

## Critical rules (do not regress)

- **TIM2 trigger ISR must outrank ADC DMA ISR**: TIM2 priority 4, DMA2 Stream
  0/1 priority 5. If the merge delays the trigger ISR, TIM2's single pending bit
  coalesces updates and ~11 % of triggers are lost.
- **The ADC scan must finish inside 100 µs**: ADC clock is PCLK2/2 = 36 MHz.
  At 18 MHz the scan was 59 µs and ADC1 SWSTART was sometimes ignored, losing
  ~1.5 % of sequences. Do not lower it without re-testing `FAULT: ADC sync`.
- **Keep the merge unrolled** (`ACQ_CHANNEL_MAP` X-macro). Table-driven indirect
  indexing slowed the DMA callback enough to lose ~11 % of triggers.
- **Packet CRC must be table-driven.** Bit-by-bit CRC-16 starved the main loop
  and overflowed the ring; same checksum, about 8x faster.
- **Rate changes must reset TIM2's counter** (`__HAL_TIM_SET_COUNTER(&htim2, 0)`
  after the new autoreload), otherwise the 32-bit timer counts through 2^32
  and stalls triggers for about a minute.
- **Timer-to-ADC uses the TIM2 update ISR writing `SWSTART`** to ADC3 then ADC1.
  The hardware TIM2 TRGO route was tested and did not trigger the ADC; do not
  switch back without scope/register verification.
- **A slave clock loss is a fault** (`FAULT: SYNC CLOCK`, all LEDs ~5 Hz, only
  reset clears it). The slave stops publishing rather than sending bad data.
- **No dynamic allocation, no blocking delays in `App_Loop()`.** DMA callbacks
  only copy a block and update ring indices; do not print from ISRs.
- **CubeMX owns ADC1/TIM2/DMA2, analog pins, ETH/LwIP/USART3/USB/I2C, and the
  boot GPIOE DIO configuration.** Do not duplicate peripheral init or NVIC
  setup in `acq.c`; change settings in `DAQBoard.ioc` and run `cubemx.cmd`.
- **B1 is active-high on PC13** with external pull-down and no internal pull.
  Never add a pull-up; it masks every press.
- **PA4 is the only spare analog output**; DAC1_OUT2 is PA5 (A6). Signal
  generator output is off after reset and clips near the rails.
- **GPIOE PE0-PE15 is the digital I/O port.** Boot state is all inputs with
  pull-down; `dio.c` writes the latch before switching a pin to output.
- **Synchronous DIO sampling is in the trigger ISR.** `Acq_TriggerFromISR()`
  reads `GPIOE->IDR` into the double-buffered slot matching the ADC1/ADC3 DMA
  half. `Acq_Start()` seeds frame 0 for the initial conversion started by
  `HAL_ADC_Start_DMA()` and starts the trigger index at 1, so every published
  block has all 40 DIO words aligned with its analog frames. Do not sample DIO
  in the DMA callback or main loop.
- **Protocol v6 appends the DIO trailer after the analog payload** and covers
  all 1440 payload bytes with the table-driven CRC. Keep the exact 1472-byte
  static assert and host/tools support for v1-v6.
- **V6-01 conditional alignment risk (v0.2.1 firmware; unchanged in v0.2.2):** DIO slot
  indexing advances on every trigger independently of ADC DMA half acceptance;
  a missed/delayed `SWSTART` can silently misalign analog/DIO or ADC1/ADC3
  frames without a duplicate-half `ADC sync` fault. Normal 36 MHz bench
  captures are clean; see `docs/V6_ALIGNMENT_INVESTIGATION.md` for evidence
  and the proposed future guard.
- **Serial console RX pacing:** fast unpaced scripted serial writes at 115200
  can drop characters because RX is single-byte interrupt with blocking echo;
  pace commands (~2 ms/char). UDP streaming/recording is unaffected.

## Status LEDs

| LED | Pattern | Meaning |
|---|---|---|
| LD1 green (PB0) | 1 Hz blink | Main loop heartbeat |
| LD2 blue (PB7) | ~2 Hz blink | Acquisition running; off when stopped/faulted |
| LD3 red (PB14) | off / 1 Hz / solid | Link down / link up idle / streaming |
| all three | ~5 Hz together | Fault; serial prints `FAULT: <reason>` once per second |

## Serial console

USART3 at 115200 8N1 through the ST-LINK VCP. Commands are case-insensitive,
line-oriented, fixed buffer length; `help` prints all commands and `status`
prints a detailed snapshot.

Core commands include `help`, `status`, `ui compact|dashboard`, `reset`,
`stream start [ip] [port]`, `stream stop`, `rate <hz>`, `sync ...`, `sig ...`
and `dio ...`. Test hooks:

```text
debug fault               stop acquisition; fault LEDs and FAULT once/s (reset to recover)
debug stall <ms>          pause acquisition drain (ring-overflow test)
debug txskip <ms>         skip UDP transmit (backpressure test)
debug linkdown / linkup   simulate PHY link-down/up while control stays up
debug sig on|off          alias for the 122.07 Hz triangle skew preset on PA4
```

## CubeMX workflow

`cubemx.cmd` copies `.ioc`, `Core/`, `LWIP/`, `.mxproject` into
`build/cubemx-sync/DAQBoard`, runs CubeMX headless with `config load`, checks
that `App_Init`/`MX_LWIP_Init` survived, and syncs generated sources back.
`cubemx.cmd -DryRun` prints the file diff first.

CubeMX 6.18 shows a confirmation dialog even with `-q`; generation waits for
OK/Yes and the script reminds you every 20 s. `Drivers/` is intentionally not
synced; because acquisition peripherals are represented in the `.ioc`, CubeMX
keeps their HAL modules enabled.

## OpenSpec

Behavior contracts live in `openspec/specs/` (`daq-acquisition`,
`daq-streaming`, `daq-status-ui`, `daq-host-app`, `daq-signal-generator`,
`daq-clock-sync`, `daq-capture-session`, `daq-digital-io`). Completed changes
are archived under `openspec/changes/archive/`. See
[Contributing](Contributing) for the workflow.
