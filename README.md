# ESP32-S3 D1 Pico

A compact ESP32-S3 development board in the D1 Mini32 (ESP32 D1 Mini) header footprint, built around the ESP32-S3-PICO-1 system-in-package. Designed in KiCad and assembled by JLCPCB.

It began as the MCU hat for a WLED automotive underglow controller, stacking onto a QuinLED DigUno, and is now a general-purpose board.

## Specifications

| | |
|---|---|
| MCU | ESP32-S3-PICO-1-N8R2 (8 MB flash, 2 MB PSRAM) |
| Power input | USB-C, or external 5 V on the header |
| 3.3 V supply | TPS82130 buck module (3 A part; see [current limit](#power)) |
| USB | USB-C, native ESP32-S3 USB (IO19/IO20) |
| Antenna | Johanson 2450AT07A0100 2.4 GHz chip antenna |
| Size | About 31 x 31 mm, 6 layers, components on both sides |

## Pinout

Viewed from the top (component side with the MCU), antenna at the top and USB-C at the bottom. Numbers are the header pin numbers in the schematic.

| Outer left | Inner left | | Inner right | Outer right |
|---|---|---|---|---|
| 1: GND | 11: EN / RST | | 21: IO46 | 31: GND0 |
| 2: GND | 12: IO00 | | 22: IO45 | 32: IO44 |
| 3: IO09 (SPI HD) | 13: IO02 | | 23: IO43 | 33: IO42 |
| 4: IO10 (SPI CS) | 14: IO04 | | 24: IO40 | 34: IO41 |
| 5: IO11 (SPI MOSI) | 15: IO01 | | 25: IO38 | 35: IO39 |
| 6: IO12 (SPI CLK) | 16: IO03 | | 26: IO48 | 36: IO47 |
| 7: IO13 (SPI MISO) | 17: IO07 | | 27: GND | 37: IO21 |
| 8: +3V3 out | 18: +3V3 | | 28: +5V_EXT in | 38: IO18 |
| 9: +5V_FUSED out | 19: IO06 | | 29: IO17 | 39: IO16 |
| 10: IO14 (SPI WP) | 20: IO05 | | 30: IO08 | 40: IO15 |

- This is the **v2.0** pinout. On v1.0 boards eight header pins are different; see [v1.0 pinout](#v10-pinout).
- **SPI:** the fast SPI pins (IO09-IO14) are together on the outer left row, in the same order as on the chip. Other SPI functions can be moved between them in firmware.
- **GPIO is 3.3 V only.**
- **Strapping pins:** IO00 (pulled up), IO45 and IO46 (pulled down) have 5.1k resistors. IO03 is also a strapping pin and has no external resistor.
- **Series resistors:** IO09, IO11-IO14, IO21, IO47 and IO48 have 33R in series.
- **IO02** also drives the activity LED.
- **GND0** (pin 31) is not connected to GND, or to anything else, on this board. It was reserved as a separate return for relay flyback current.
- **Not on the header:** IO19/IO20 (used for USB) and IO33-IO37.

## Power

```
USB-C VBUS ----> TPS2121 ----> +5V_FUSED ----> TPS82130  ----> +3V3
+5V_EXT -------> power mux
```

- **`+5V_EXT` is 5 V only.** Do not connect 12 V or vehicle power; convert it to 5 V first. Vehicle voltage can overheat D505, and spikes can exceed the mux's 24 V limit.
- The mux feeds the board from either input and allows both to be connected. From v2.0, USB has priority when both are present.
- Unplugging USB while running from both may cause a brief dip on the 3.3 V supply, which could reset the ESP32.
- **Current limit:** about 1.24 A nominal, set by R509 (100k). This covers both the 3.3 V supply and anything drawn from `+5V_FUSED`. The buck's 3 A rating is headroom.
- **Overvoltage:** USB is cut off above about 6.2 V, and `+5V_EXT` above about 6.5 V (6.2 V on v1.0).
- `+5V_FUSED` is protected by the mux's electronic current limit; there is no physical fuse.

## LEDs

| LED | Meaning |
|---|---|
| Blue | Activity, on IO02. **Active low:** lit when IO02 is low |
| Green | Running from USB |
| Orange (front) | Running from external 5 V |
| Orange (back) | External 5 V polarity is reversed (see [known issues](#known-issues)) |

The LEDs are dim by design.

## Flashing

The board normally flashes over USB with no button presses.

To force download mode, for example on a blank board or if firmware has stopped USB from responding:

1. Hold **Boot**, or connect IO00 (pin 12) to GND.
2. Press and release **Reset**.
3. Release Boot, then flash.

## Design notes

- **Layers:** top signal, In1 ground, In2 signal and ground, In3 ground, In4 power (+3V3 and VBUS), bottom signal and power.
- **Antenna:** copper is kept clear on all layers in an area of about 5 x 3 mm, following the manufacturer's layout. The matching network is not fitted: R411 is a copper bridge between its pads, and C406 and C407 are empty. To tune the antenna, cut the bridge and fit parts in all three positions.
- **3.3 V setting:** R510 (100k) over R511 + R512 (26.1k + 5.1k in series) sets the buck's output to 3.36 V. A bad joint at R510 or the buck's FB pin can raise the output well above 3.3 V, so measure `+3V3` on a new board before connecting anything to it. C515 (4.7 nF) gives about 2.4 ms of soft start.
- **Reverse polarity:** a Schottky diode (D506) in the mux's ground connection blocks current through the mux if external 5 V is reversed.
- **Surge protection:** D501-D505 are all the DOWO PESD12VV1BL (LCSC C29779757), a 12 V bidirectional TVS that clamps at 21 V maximum, below the mux's 24 V limit. Order by LCSC number: Nexperia's part of the same name clamps at 38 V.
- **Few unique parts:** resistor values are limited to 33R, 470R, 5.1k, 26.1k and 100k to reduce assembly cost.

## Known issues

These affect v1.0, the boards ordered in June 2026. They have no revision marking.

- **Reversed external 5 V:** D505 is a unidirectional TVS on these boards, so it conducts if `+5V_EXT` is reversed. That shorts the supply and may keep the red LED (orange from v2.0) from lighting. Found by analysis, not bench-tested. Fixed in v2.0.
- **No fixed USB priority:** with USB and external 5 V both connected, the mux picks the higher voltage instead of always using USB. Found by analysis, not bench-tested. Changed in v2.0.

### v1.0 pinout

These header pins are different on v1.0. All others are the same. A v1.0 board works with hardware made for v2.0 if the firmware uses the v1.0 GPIO numbers and the hardware does not need the SPI pins.

| Pin | v1.0 | v2.0 |
|---|---|---|
| 3 | IO01 | IO09 |
| 4 | IO03 | IO10 |
| 5 | IO10 | IO11 |
| 7 | IO14 | IO13 |
| 10 | IO07 | IO14 |
| 15 | IO09 | IO01 |
| 16 | IO11 | IO03 |
| 17 | IO13 | IO07 |

### Next revision (v2.0)

Marked `v2.0` on the back, next to the copyright date. Not built yet. An intermediate v1.1 was never built; its changes are included here. The files in `jlcpcb/production_files/` are still v1.1 and must be regenerated before ordering.

**When ordering:** select vias that are **filled and capped** (epoxy filled, plated over). The board has vias in component pads, and unfilled vias there can draw solder away from the joints.

- [x] Move the fast SPI pins to the outer left header row
- [x] Replace D505 with a bidirectional TVS, and use the same part for D501-D505
- [x] Change the Boot and Reset buttons from side-press to top-press (Omron B3U-1000P, same footprint)
- [x] Give USB priority over external 5 V: R506 to 26.1k, R507 to 33R, R508 to 5.1k

### To verify

- [ ] USB priority on the first v2.0 board: with USB connected and about 5.3 V on `+5V_EXT`, the green LED should stay lit.
- [ ] Whether unplugging USB while external 5 V is connected resets the ESP32.

## Files

| Path | Contents |
|---|---|
| `ESP32-S3 Pico D1.kicad_pro` | KiCad project; open this one |
| `ESP32-S3 Pico D1-Main.kicad_sch` | Header and connections between sheets |
| `ESP32-S3-PICO-1.kicad_sch` | MCU, antenna and series resistors |
| `USB_Power_Interface.kicad_sch` | USB-C, power mux and buck converter |
| `User_Interface.kicad_sch` | Buttons and LEDs |
| `jlcpcb/production_files/` | Gerbers, BOM and placement file for JLCPCB |

## License

Copyright (c) 2026 Robert Kean

This source describes Open Hardware and is licensed under the CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W v2). You may use, modify and distribute it, and make products from it, under the terms of that licence. See [LICENSE](LICENSE) for the full text.

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. See the licence for the applicable conditions.

SPDX-License-Identifier: `CERN-OHL-W-2.0`

Source location: <https://github.com/rhkean/kicad_ESP32-S3_D1_Pico>

This project is not affiliated with or endorsed by Espressif Systems. ESP32-S3 is named only to identify the chip used.
