# Testing and Troubleshooting

## Host test suite

```bat
python -m pip install -e "host[test]"
python -m pytest host\tests
```

The suite covers protocol codec, client, simulator, session/recorder,
interpreter/CLI, netcheck, packaging helpers and offscreen PySide6 widgets. It
needs no board and must not run while a `daq ui` window owns UDP data ports.
Windows CI runs the same tests plus the portable build on `host/**` changes and
pull requests.

To verify the public/host package from the repo tree without an existing
editable install, point `PYTHONPATH` at `host` and run the tests.

## Firmware build and bench checks

A firmware change is verified in this order:

```bat
build.cmd
flash.cmd
monitor.cmd -Seconds 10
python tools\udp_receiver.py --seconds 10
```

Expected:

- Build ends with the RAM/FLASH usage table and exit 0.
- Flash reports `Flashed via SWD`.
- Serial status every 2 s: `ACQ ~10000Hz blk=... drop=0 err=0 | NET up ...`
- Receiver: ~156 packets in 10 s (250 pps), ~10.00 kSPS/channel, `invalid: 0`,
  VREF raw 1491-1499. One initial sequence gap is normal while ARP resolves.
- A 60 s capture is the regression check: 0 invalid, 0 board drops, at most
  one initial sequence gap.

Useful bench tools:

```bat
python tools\udp_receiver.py --seconds 10 --csv capture.csv
python tools\adc_check.py --board 192.168.1.51 --seconds 3
python tools\adc_skew.py --board 192.168.1.51 --seconds 10
python tools\stream_lifecycle.py --board 192.168.1.51 --no-replace
```

The analog electrical check procedure is in
[docs/ADC_ELECTRICAL_CHECK.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/ADC_ELECTRICAL_CHECK.md).
The AI-assisted workflow and deterministic test hooks are in
[docs/DEVELOPMENT.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/DEVELOPMENT.md).

## Hardware-verified results (summary)

| Test | Result |
|---|---|
| 60 s UDP capture | 14,997 packets, 599,880 frames |
| Rate | 250.0 pps, 10.00 kSPS/channel, 170.0 kSPS aggregate |
| Integrity | 0 invalid, 0 board drops, 0 DMA errors |
| 5-minute soak | 74,997 packets, 250.0 pps, 0 invalid |
| VREFINT | raw 1489-1495 |
| Ring overflow (`debug stall 1000`) | `dropped=219`, acquisition continued |
| TX backpressure (`debug txskip 2000`) | TX skip rises, host max timestamp gap ≈ 2010 ms |
| Fault injection (`debug fault`) | all LEDs ~5 Hz, `FAULT` once/s, `acq: stopped` |
| Link loss/recovery | `NET down` → `NET up`, ping/UDP recovered |
| STOP lifecycle | no packets after acknowledgement |
| Discovery | `HELLO` returns 17 descriptors, `RATE 5000` idle accepted / streaming refused |
| Shared clock | 10 min two-board run, 0 invalid/0 lost; aligned end ticks 15 apart; residual skew -3.86 / -3.80 µs |
| Digital I/O | boot/reset safe, loopback PE0→PE8 both directions, 10 s stream while toggling DIO: 2,499 packets, 0 invalid, 0 gaps, 0 drops |

## Common problems

| Symptom | Check / fix |
|---|---|
| No SWD probe found | Close any **STLinkUpgrade** window; check `probe.cmd`, JP1/IDD power and target voltage ~3.3 V. |
| OpenOCD "Infinite eval recursion" | Use `interface/stlink-dap.cfg` via `openocd.cfg` (never HLA `interface/stlink.cfg`). |
| `DEV_CONNECT_ERR` / `LIBUSB_ERROR_ACCESS` | Probe busy or open dialog owns it; close it, or select the right `-StlinkSn <SN>` with two boards attached. |
| Board pings but no UDP frames | Do not put a jumper on **D11 / PA7 (`RMII_CRS_DV`)**; check firewall for UDP 5001-5010 and verify the host NIC is on the board's `/24` (any free address, e.g. `.102` or `.106`). On Windows venvs target the base `python.exe`, not `.venv\Scripts\python.exe`; see [Network Troubleshooting](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/NETWORK_TROUBLESHOOTING.md). |
| `daq ui` opens but Connect has no reply | Check `ping <board-ip>`, host subnet mask, VPN/route, and the board address field; run `daq info --board <ip>` and check the firewall/security software. |
| Connect/Start works but `pps=0` | Close the GUI and run `daq info` and `daq monitor --seconds 3`: `stream=off` means Start was not sent; `stream=on` with increasing `tx` but `silent` means inbound UDP is blocked or the board destination is wrong. See Network Troubleshooting. |
| Host cannot connect in demo/hardware | Only one process may own the UDP data ports (`stm32daq/pidlock.py`); close another `daq ui`/`daq capture` or use another board/window. |
| B1 press ignored | B1 is **active-high PC13 with external pull-down and no internal pull**; never add a pull-up. |
| First capture shows one lost sequence | Expected ARP resolution; later gaps are real loss. |
| `drop` climbs while running | Main loop stalled (serial/disk/etc.); inspect debug hooks, ring depth and CRC/main-loop load. |
| `FAULT: SYNC CLOCK` | Slave saw no CLK edge for 10 ms. Reconnect CLK/GND, **reset** the board (fault is reset-only), then re-arm. |
| Board rate shows 0Hz with `err=0` | Stale TIM2 count after a rate change; firmware resets TIM2 counter in `Acq_SetRate()`; re-flash current firmware. |
| CubeMX regeneration looks hung | CubeMX 6.18 opens a confirmation dialog even with `-q`; click OK/Yes. Use `cubemux.cmd -DryRun` first and always `cubemx.cmd` (never raw CubeMX) to keep USER CODE/MAC override. |
| `ADC sync` fault | An ADC half arrived twice before pairing; verify ADC clock PCLK2/2, TIM2 priority 4, DMA priority 5, unrolled merge, and no slow code in callbacks. |
| Old firmware shows `ERR UNKNOWN` for `DIO`/`SYNC` | Commands are newer than the firmware; flash current build. Host DIO status shows `dio=-` gracefully on older firmware. |
| Public build fails to find HAL | Run `fetch-deps.cmd` once after cloning; Drivers/Middlewares are not redistributed in the public repo. |

For deeper diagnosis use `debug.cmd -Batch` (stop at `main()` and backtrace) or
`debug.cmd`, and the register addresses in `docs/DEVELOPMENT.md`. Physical
damage/overvoltage checks and analog input verification are in
`docs/ADC_ELECTRICAL_CHECK.md`. All engineering rules and known pitfalls are
maintained in
[AGENTS.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/AGENTS.md).
