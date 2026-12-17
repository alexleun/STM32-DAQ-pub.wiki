# Hardware

Pin map, connectors, electrical limits and bench wiring for the
**NUCLEO-F746ZG** (STM32F746ZGT6). The full source-of-truth pin table is
[docs/PINOUT.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/PINOUT.md);
CubeMX settings are in `DAQBoard.ioc` and described in
[docs/ADC_CONFIG.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/ADC_CONFIG.md).

## Board and clocks

| Item | Value |
|---|---|
| MCU | STM32F746ZGT6, Cortex-M7, LQFP144 |
| HSE / SYSCLK | 8 MHz bypass from ST-LINK MCO / 72 MHz |
| APB1 / APB2 | 36 MHz / 72 MHz |
| Flash latency / scale | 2 WS / voltage scale 3 |
| Ethernet | RMII, LAN8742A PHY address 0 |
| USB | OTG FS device (PA8-PA12), power switch PG6 / over-current PG7 |
| Serial console | USART3 PD8/PD9, 115200 8N1 via ST-LINK VCP |
| SWD | PA13 SWDIO, PA14 SWCLK, PB3 SWO |
| User button | B1 = PC13, **active-high**, external pull-down, no internal pull |
| LEDs | LD1 green PB0, LD2 blue PB7, LD3 red PB14, active high |

## Analog inputs (ADC1 + ADC3)

| Channel | MCU pin | ADC channel | Notes |
|---|---|---|---|
| A0 | PA3 | ADC1_IN3 | |
| A1 | PC0 | ADC1_IN10 | |
| A2 | PC3 | ADC1_IN13 | |
| A3 | PF3 | ADC3_IN9 | |
| A4 | PF5 | ADC3_IN15 | |
| A5 | PF10 | ADC3_IN8 | |
| A6 | PA5 | ADC1_IN5 | shared with DAC1_OUT2 (not used) |
| A7 | PA6 | ADC1_IN6 | |
| A8 | PB1 | ADC1_IN9 | |
| A9 | PC2 | ADC3_IN12 | |
| A10 | PF4 | ADC3_IN14 | |
| A11 | PF6 | ADC3_IN4 | |
| A12 | PF7 | ADC3_IN5 | |
| A13 | PF8 | ADC3_IN6 | |
| A14 | PF9 | ADC3_IN7 | |
| VREFINT | internal | ADC1_IN17 | nominal ~1491-1499 raw at 3.3 V |
| Temperature | internal | ADC1_IN18 | die sensor, uncalibrated |

Input range is **0-3.3 V**. Analog pins are **not 5 V tolerant**; never apply
5 V to an analog input. `A0`-`A2` are on Arduino CN9, `A3`-`A5` on CN9/CN10
depending on the channel; see
[docs/ADC_ELECTRICAL_CHECK.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/ADC_ELECTRICAL_CHECK.md)
for connector positions and a jumper check procedure.

**Important connector warning:** Arduino digital **D11 is PA7 =
`RMII_CRS_DV`**. A jumper on it (for example to 3V3) holds the PHY's CRS_DV
line so the link still says up but no frames pass. Use the Morpho pins for
A6-A8 if needed.

## Digital I/O (DIO0-DIO15)

GPIOE is a complete 16-bit digital port:

- **DIO0-DIO15 = PE0-PE15**, bit N = PEn.
- **3.3 V CMOS only** — no 5 V signals.
- Boot/reset: all 16 are inputs with internal pull-down and output latch 0.
- Each line can be input or push-pull output at run time; inputs have
  selectable internal pull-down/up/no-pull.
- Header locations are in [Digital I/O](Digital-IO) and
  [docs/PINOUT.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/PINOUT.md#digital-io-port-dio0-dio15).

## Shared clock bus

| Signal | Pin | Header | Idle |
|---|---|---|---|
| CLK | PA0 | Morpho header, silkscreen `PA0` | input pull-down (master drives TIM2_CH1 AF push-pull) |
| SYNC | PF14 | Arduino digital D4 (CN8) | input pull-down (master drives push-pull) |
| GND | common ground | CN8/Morpho GND | — |

Both lines are 3.3 V CMOS. Master emits a 10 kHz clock on PA0 and a 5 ms SYNC
pulse on PF14 when armed; slaves count CLK rising edges and latch on SYNC.
A slave that sees no CLK edge for 10 ms faults with `SYNC CLOCK` (reset-only
recovery). See [Shared Clock](Shared-Clock) and
[docs/BOARDS.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/BOARDS.md).

## Bench signal output (PA4)

PA4 is DAC1_OUT1, driven from a 256-point table by TIM6 through DMA1 Stream 5.
Waveforms: `sine`, `triangle`, `ramp`, `square`, `saw`, `dc`; 1 Hz-10 kHz.
Off after reset. The output buffer clips near the rails (about 61-4043 counts
at 3.3 V). Controlled by `sig ...` commands or `Tools → Signal generator`.

## Power and ground

- Target voltage ~3.2-3.3 V with JP1/IDD fitted; `probe.cmd` shows probe,
  COM port and MBED drive information.
- Always connect a common ground between boards, generators and DAQ inputs.
- Ground points include CN8 pins 11/13 and CN10 pins 5/17/22/27; +3V3 is CN8
  pin 7; +5V is CN8 pin 9 and must never be applied to an analog input.

## On-board MCU pin usage summary

| Function | Pins |
|---|---|
| Analog A0-A14 | PA3, PC0, PC3, PF3, PF5, PF10, PA5, PA6, PB1, PC2, PF4, PF6-PF9 |
| PA4 generator | PA4 |
| Shared clock | PA0, PF14 |
| Digital I/O | PE0-PE15 |
| Ethernet RMII | PA1, PA2, PA7, PC1, PC4, PC5, PG11, PG13, PB13 |
| USB OTG FS | PA8-PA12, PG6, PG7 |
| USART3 console | PD8, PD9 |
| I2C1 | PB8, PB9 |
| LEDs / button | PB0, PB7, PB14, PC13 |
| Debug | PA13, PA14, PB3 |
| Oscillators | PH0/PH1 (HSE), PC14/PC15 (LSE) |

Remaining unused GPIOs include PD0-PD7 (a clean 8-bit candidate), PC6-PC12,
PF0-PF2/PF11-PF13/PF15, PG0-PG5/PG8-PG10/PG12/PG14/PG15, PB2/PB4/PB5/PB6/
PB10/PB11/PB12/PB15 and PA15. A future second digital port can use some of
these without touching acquisition, Ethernet, clock or generator pins.
