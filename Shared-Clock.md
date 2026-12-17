# Shared Clock

Two or more boards can sample on the **same instants** by sharing a short wired
clock bus. The full wiring, procedure and recorded measurements are in
[docs/BOARDS.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/BOARDS.md#shared-clock-wiring).

## Wiring

| Signal | Pin | Header | Notes |
|---|---|---|---|
| CLK | PA0 | Morpho header (silkscreen PA0) | 10 kHz square wave from master; input pull-down on slaves |
| SYNC | PF14 | Arduino digital D4 (CN8) | 5 ms pulse from master when armed; input pull-down on slaves |
| GND | adjacent GND | CN8 / Morpho GND | **connect common ground** |

Both lines are 3.3 V CMOS. Master drives both; slaves only listen. A board in
`standalone` or `slave` role leaves PA0 as an input; the master switches PA0
to TIM2_CH1 AF1 at run time. PA0 is not a user button (B1 remains PC13).

## Roles and tick

Each board has a role, default `standalone`:

- **standalone** — internal TIM2 triggers its own ADC at 10 kHz (default).
- **master** — internal TIM2 triggers its ADC **and** drives the 10 kHz CLK
  square wave on PA0; can emit SYNC on PF14.
- **slave** — ADC sequences trigger from CLK rising edges on PA0 via EXTI0;
  its internal timer is not the trigger source.

Every board counts accepted triggers in a free-running **32-bit tick**.
Changing role stops streaming, resets tick/latch/epoch and restarts
acquisition. Roles are stored in RTC backup registers and survive a reset, but
are lost on power cycle (back to standalone).

## Arming and offsets

1. Set roles while idle: one **master**, the others **slave**.
2. Start streaming if using the simulator/boards that need triggers to advance
   (physical boards trigger continuously regardless of host stream).
3. Host sends `SYNC ARM` to the master. On its next trigger the master pulses
   SYNC for 5 ms and latches its tick; every slave's EXTI latches its own tick
   on the SYNC rising edge and increments `epoch`.
4. Host reads `SYNC STATUS` from every board and computes

```text
offset = master_latched - slave_latched
```

For any later slave block whose `sync_tick` is `T`, its sample axis on the
master clock is:

```text
master_tick = (T + offset) mod 2^32
```

The tick is computed at the trigger count of the block's **last** frame; the
first frame is `sync_tick - 39` for 40-frame blocks. `epoch` increases on each
accepted latch so a host can reject a stale latch after arming. The counter is
never reset by `SYNC`; it wraps after about **119 hours** at 10 kHz, so use
modulo-2^32 arithmetic.

Example Python arming from `docs/PROGRAMMING_GUIDE.md`:

```python
master = DaqClient("192.168.1.50", data_port=5001)
slave = DaqClient("192.168.1.51", data_port=5002)
master.connect(); slave.connect()
master.sync_role("master")
slave.sync_role("slave")
master.start(); slave.start()
before = (int(master.sync_status()["epoch"]), int(slave.sync_status()["epoch"]))
master.sync_arm()
while True:
    sm, ss = master.sync_status(), slave.sync_status()
    if int(sm["epoch"]) > before[0] and int(ss["epoch"]) > before[1]:
        break
offset = int(sm["latched"]) - int(ss["latched"])
```

## Host window workflow

- Select a board tab, choose **Clock → Master / Slave / Standalone**.
- Press **Clock → Arm sync**. The host pulses the master and reads every
  board's latched count; status shows `clock=<role> tick=<n>` and
  `offset=<n>`. If a board did not latch a fresh epoch, the arm fails and
  names the board without claiming alignment.
- Recordings include a `tick` column in every v5/v6 CSV row and a `clock` object
  in `meta.json` (role, master address, armed flag, latched tick,
  `offset_ticks`). Add `offset_ticks` to a slave row's `tick` to align it with
  the master.

## Clock-loss fault

A slave that sees **no CLK edge for 10 ms** stops publishing and enters the
clock fault:

- `STATUS` reports `fault=sync-clock`.
- All three LEDs blink together at ~5 Hz and serial prints
  `FAULT: SYNC CLOCK` once per second.
- The window shows a red `clock=` chip and a `!` on that board's tab; other
  boards keep streaming/recording.
- **Only a board reset clears the fault.** Reconnect CLK/GND, reset the board
  and re-arm.

The loss check reads the last-edge timestamp before `HAL_GetTick()` to avoid
an unsigned underflow race (see archived shared-clock design notes).

## Accuracy

On the two-board bench (master PA4 100 Hz triangle fed into A2 on both boards,
two 10 s aligned captures), residual sample skew was **-3.86 µs** and
**-3.80 µs** (slave samples earlier than master), inside the 5 µs target.
A 10-minute run produced 150,166 master blocks and 150,165 slave blocks with
0 invalid/0 lost packets on both, aligned end ticks 15 apart. Timing
measurements used the intra-board skew method in `tools/adc_skew.py`; see
`docs/BOARDS.md` for details and the script log.

Related specs: `openspec/specs/daq-clock-sync/spec.md`,
`daq-acquisition`, `daq-streaming`, `daq-host-app`, `daq-capture-session`,
`daq-status-ui`.
