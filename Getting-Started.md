# Getting Started

From a fresh clone to a live USB/Ethernet stream and a recorded session.

## Prerequisites

- Windows 11 (the helper scripts are PowerShell/CMD wrappers).
- **STM32CubeIDE 2.2.0** installed (provides bundled GCC, CMake, Ninja,
  OpenOCD, STM32CubeProgrammer and STM32CubeMX; override with
  `STM32CUBEIDE_ROOT` if needed).
- The **STM32CubeF7** package installed (CubeIDE/CubeMX can download it).
- Python 3 for the host tools and tests.
- A NUCLEO-F746ZG connected by USB (ST-LINK) and Ethernet.

## 1. Fetch the ST libraries

The ST HAL, CMSIS, LAN8742 BSP and LwIP sources are not redistributed in the
public repository. Copy them once from your local ST installation:

```bat
fetch-deps.cmd
```

This populates the git-ignored `Drivers/` and `Middlewares/` directories.

## 2. Build, flash and observe

```bat
build.cmd
flash.cmd
monitor.cmd -Seconds 10
```

Expected serial output every 2 s:

```text
[    2.019] ACQ 10000Hz blk=499 drop=0 err=0 | NET up stream=off tx=0 skip=0 | vref=1493 temp=934 phy=100F
```

`flash.cmd` programs over SWD, verifies and resets. Other helpers:

```bat
build.cmd -Config Release
build.cmd -BoardIp 192.168.1.51   :: build a fleet member
flash.cmd -StlinkSn <SN>          :: select a probe when two are attached
probe.cmd                         :: list ST-LINKs, COM ports and MBED drives
debug.cmd -Batch                  :: stop at main and print a backtrace
cubemx.cmd -DryRun                :: preview CubeMX regeneration
```

The serial console is ST-LINK VCP at **115200 8N1** (`COM4`/`COM5` typical).
Type `help` for commands; `status` prints a detailed snapshot; B1 (PC13)
toggles the display mode and a 2 s hold prints help.

## 3. Prepare the wired Ethernet

The DAQ LAN is normally isolated with no DHCP server:

```bat
host-ip.cmd
```

This sets only the wired NIC to `192.168.1.106/24`; Wi-Fi stays on DHCP. Any
free address in `192.168.1.0/24` works (for example `192.168.1.102/24`). The
board defaults to `192.168.1.50`, reachable by `ping 192.168.1.50`.

## 4. Capture the UDP stream

```bat
python tools\udp_receiver.py --seconds 10
python tools\udp_receiver.py --seconds 10 --csv capture.csv
python tools\udp_receiver.py --board 192.168.1.51 --data-port 5002 --seconds 10
```

Expected: about **250 packets/s**, **10.00 kSPS per channel**, **0 invalid**
packets, and one initial sequence gap is normal while ARP resolves. If no
packets arrive, check the Windows firewall for inbound UDP 5001-5010 for the
real Python process image (the host window's network dialog prints the exact
rule; on Windows venvs this is the base `python.exe`, not the
`.venv\Scripts\python.exe` redirector). See
[docs/NETWORK_TROUBLESHOOTING.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/NETWORK_TROUBLESHOOTING.md).

## 5. Install and try the host application

Core only (CLI + tests, no Qt):

```bat
python -m pip install -e host
```

Window + tests + packaging:

```bat
python -m pip install -e "host[gui,test,package]"
daq ui
```

Click **Demo** in the toolbar to run the built-in simulator with no hardware.
With a board connected, type/scan its address, press **Connect**, then
**Start** and **Record**. The **Tools** menu has Channel scaling, Temperature
offset, Signal generator and **Digital I/O**. The restorable **Digital inputs**
dock shows the live v6 D0-D15 levels and DIO word, and v6 captures include a
`DIO` CSV column. The status bar shows DIO configuration state for the active
board alongside `pps`, `lost`, `invalid`, `clock`, `vref`, `temp`, `phy` and
`rec`.

CLI examples:

```bat
daq info --board 192.168.1.50
daq check --board 192.168.1.50 --seconds 3
daq capture --board 192.168.1.50 --seconds 60 --out D:\runs --run-name pump-test
daq monitor --board 192.168.1.50 --seconds 10
```

## 6. Run the quickstart demo project

No extra dependencies; the simulator is in-process:

```bat
python examples\quickstart\demo.py
python examples\quickstart\raw_udp.py
```

Against a board:

```bat
python examples\quickstart\demo.py --board 192.168.1.50
python examples\quickstart\raw_udp.py --board 192.168.1.50
```

## 7. Verify the test suite

```bat
python -m pytest host\tests
```

The tests cover the protocol codec, client, capture session, simulator, CLI,
interpreter, network helpers and offscreen PySide6 widgets. They do not need a
board (and must not run while a `daq ui` window owns the data ports).

## Next steps

- Wire and use **analog inputs**: [Hardware](Hardware) and
  [docs/ADC_ELECTRICAL_CHECK.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/ADC_ELECTRICAL_CHECK.md).
- Use digital lines: [Digital I/O](Digital-IO).
- Align two boards: [Shared Clock](Shared-Clock).
- Write your own client: [Programming](Programming).
