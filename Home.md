# STM32-DAQ Wiki

Bare-metal **17-channel DAQ firmware** for the **NUCLEO-F746ZG** (STM32F746ZGT6),
with 10 kSPS per channel, Ethernet/UDP streaming, shared-clock alignment, 16-bit
digital I/O, a PA4 test-signal generator, and a Windows host application
(PySide6 window + CLI).

This wiki is the **entry portal**: start here, then follow the links to the
canonical documentation in the repository.

## Start here

| I want to... | Read |
|---|---|
| Build, flash and take my first capture | [Getting Started](Getting-Started) |
| Know the pins, headers, voltage limits and wiring | [Hardware](Hardware) |
| Understand the firmware pipeline and timing rules | [Firmware](Firmware) |
| Use the Windows window, CLI and capture format | [Host Application](Host-App) |
| Parse or send UDP packets myself | [UDP Protocol](Protocol) |
| Use GPIOE PE0-PE15 as digital input/output | [Digital I/O](Digital-IO) |
| Align two boards with the clock bus | [Shared Clock](Shared-Clock) |
| Write a Python program or extend the firmware | [Programming](Programming) |
| Run tests and diagnose a problem | [Testing and Troubleshooting](Testing-and-Troubleshooting) |
| Report an issue or send a pull request | [Contributing](Contributing) |

## What it does

- Samples **15 external analog inputs (A0-A14)** plus **VREFINT and temperature**
  at 12 bits on every **10 kHz** trigger — **170 kSPS aggregate**.
- ADC1 and ADC3 are paired and merged into **40-frame blocks**, with a 32-block
  SPSC ring and explicit drop accounting.
- Streams **250 UDP packets/s** (1472 B each, protocol v6) with sequence number,
  board timestamp, shared-clock `sync_tick`, 16-bit DIO trailer and CRC-16/CCITT.
- Aligns boards with a **wired shared clock** (10 kHz CLK on PA0, SYNC pulse on
  PF14), with master/slave roles and sub-5 µs residual skew on the bench.
- Provides a **16-bit digital I/O port** on GPIOE PE0-PE15 (`DIO0`-`DIO15`),
  3.3 V CMOS, with per-line direction, output latch, pull mode and pin readback.
- Captures all 16 DIO bits **synchronously on every 10 kHz trigger** in protocol
  v6 and streams them with the analog samples (host `DIO` CSV column and live
  **Digital inputs** dock).
- Generates a **test waveform on PA4** (DAC1): sine, triangle, ramp, square, saw
  or DC, 1 Hz-10 kHz, off after reset.
- Runs **bare-metal LwIP (`NO_SYS=1`)** on the on-board LAN8742A PHY; no RTOS.
- Supports an isolated **no-DHCP LAN**: static host/board IPv4 and a
  UID-derived unique MAC per board.
- Ships a **Windows host application** with live trends, per-board views, CSV +
  `meta.json` recording, multi-board Grid/Overlay layouts, network diagnostics,
  a demo simulator, and a command-line interface (`daq`).
- Keeps hardware configuration in CubeMX (`DAQBoard.ioc`) and behavior contracts
  in **OpenSpec** (`openspec/specs/` and archived changes).

## Hardware at a glance

| Item | Value |
|---|---|
| Board | NUCLEO-F746ZG, STM32F746ZGT6, LQFP144 |
| Debug probe | on-board ST-LINK/V2-1 (SWD + virtual COM port) |
| Console | USART3, 115200 8N1, ST-LINK VCP (`COM4`/`COM5` typical) |
| Ethernet | LAN8742A, RMII, PHY address 0 |
| Clock | HSE 8 MHz bypass from ST-LINK MCO / SYSCLK 72 MHz |
| Board IPv4 | `192.168.1.50/24` default; per-board at build time |
| Host IPv4 | `192.168.1.106/24` example static on the wired NIC; any free address in `192.168.1.0/24` works |
| UDP ports | control `5000`, data `5001` (selectable per `START`) |
| Analog inputs | A0-A14, VREFINT, temperature |
| Digital I/O | DIO0-DIO15 = PE0-PE15, 3.3 V only; synchronously sampled in v6 |
| Bench stimulus | PA4 = DAC1_OUT1 signal generator |
| Shared clock | CLK = PA0, SYNC = PF14, common GND |

## Canonical documentation

- [README](https://github.com/alexleun/STM32-DAQ-pub/blob/main/README.md)
- [Programming Guide](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/PROGRAMMING_GUIDE.md)
- [Host Application Manual](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/HOST_APP.md)
- [Network Troubleshooting](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/NETWORK_TROUBLESHOOTING.md)
- [GUI Performance Benchmarks](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/GUI_PERFORMANCE.md)
- [UDP Protocol](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/UDP_PROTOCOL.md)
- [Pinout and Clock Tree](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/PINOUT.md)
- [ADC Configuration](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/ADC_CONFIG.md)
- [Two-Board Fleet](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/BOARDS.md)
- [Agent/Engineering Rules](https://github.com/alexleun/STM32-DAQ-pub/blob/main/AGENTS.md)
- [Quickstart Demo Project](https://github.com/alexleun/STM32-DAQ-pub/tree/main/examples/quickstart)
- [OpenSpec Capabilities](https://github.com/alexleun/STM32-DAQ-pub/tree/main/openspec/specs)
- [Archived Changes](https://github.com/alexleun/STM32-DAQ-pub/tree/main/openspec/changes/archive)
- [Contributing](https://github.com/alexleun/STM32-DAQ-pub/blob/main/CONTRIBUTING.md)
- [Issues](https://github.com/alexleun/STM32-DAQ-pub/issues) / [Pull Requests](https://github.com/alexleun/STM32-DAQ-pub/pulls)

## Project status

Working prototype, hardware-verified on two NUCLEO-F746ZG boards. Current
public release is **v0.2.2** (host GUI performance and network diagnostics;
firmware and protocol v6 wire format unchanged from v0.2.1). Host tests cover
the Python core, CLI, simulator and offscreen GUI (`python -m pytest
host\tests`, 181 tests). This wiki summarizes behavior; the OpenSpec specs and
`AGENTS.md` are the source of truth for implementation details; known
limitations (V6-01 conditional alignment risk in the v0.2.1 firmware and
serial RX pacing) are documented in the v0.2.2 release notes and Host
Application page.
