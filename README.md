# GR86 DRL

Replacement daytime running light (DRL) boards for the headlamps of a 2024 Toyota GR86, controlled by WLED. Each board has 11 individually controlled RGBW LEDs on single-layer aluminium. The project holds one right and one left board on a shared panel. Designed in KiCad for assembly by JLCPCB.

It is designed to work together with the matching [DemonEye board](https://github.com/rhkean/kicad_DemonEye). See [use with the DemonEye board](#use-with-the-demoneye-board).

**Status:** v0.6.0.0. The design checks are clean, but this version has not been built or tested. See [before ordering](#before-ordering).

## Specifications

Values are per board.

| | |
|---|---|
| LEDs | 11x QLSP06RGBXWAJ (RGBW, 3 x 3 mm), 26.4 mm apart |
| LED controllers | 11x WS2814B, one per LED |
| LED drivers | 44x BCR421UFDQ constant-current, one per colour per LED |
| LED current | White about 190 mA; red, green and blue about 85 mA each (estimated) |
| Power supply | 5x TPSM33620-Q1 converters, 5.4 V, each feeding two or three LEDs |
| Input | Vehicle 12 V |
| Input current at 14.1 V | About 1.0 A with white only, 2.2 A with all colours, at full brightness |
| Size | About 300 x 35 mm, tapered, 1.6 mm aluminium, one copper layer |

## Connector

CN101 (right board) and CN201 (left board) are 4-pin, 2.0 mm JST PA headers.

| Part | Number | LCSC |
|---|---|---|
| Header on the board | BM04B-PASS-1-TFT(LF)(SN) | C265298 |
| Plug | PAP-04V-S | C161865 |
| Plug contacts | SPHD-001T-P0.5 | C246755 |

Use 22 AWG wire for power and ground. The connector is rated for 3 A at that size, and to 85 °C including its own heating. The header is 8.9 mm tall and the wires leave from the top, so the light bar needs an opening above it.

| Pin | Signal | Notes |
|---|---|---|
| 1 | GND | |
| 2 | +V_BAT | Vehicle 12 V, from the headlamp's CLL supply |
| 3 | DATA | From WLED or the DemonEye board |
| 4 | GND | |

Build the harness from this table. Earlier versions used a different connector and pin order.

## Use with the DemonEye board

The two boards are designed to work together. They can be connected in series, but this is not required: each board also works on its own.

In series, on each side of the car:

```
WLED --> DemonEye --> DRL
         LED 1        LEDs 2-12
```

- Connect DemonEye's D_OUT (CN1 pin 4) to this board's DATA (pin 3), and connect the grounds together.
- In WLED, set the output to 12 LEDs. DemonEye is LED 1 because its three LEDs act as one, and this board is LEDs 2-12.
- WLED segments count from 0, so DemonEye is start 0, stop 1 and the DRL is start 1, stop 12.
- Both boards use the same colour order, so one setting covers both.
- The DRL gets its data through DemonEye. If DemonEye loses power or fails, the DRL loses its data too. The headlight cut-off (SRH) does not affect this: it turns off only DemonEye's LEDs, and the data still passes through.

Without DemonEye, connect WLED straight to DATA and set the output to 11 LEDs.

## WLED settings

| Setting | Value | Why |
|---|---|---|
| Color Order | RGB | With the swap below, sends red, white, blue, green |
| Swap | W & R | Do not use "W & G": WLED swaps byte positions, so that setting gives the wrong colours |
| Auto-calculate W channel from RGB | Accurate | Plain white uses only the white LED, which gives the most light for the heat |
| Automatic brightness limiter | On | See [heat](#heat) |

The colour settings come from the datasheets and the WLED source code. They have not been tested on a built board.

The WS2814B outputs are not wired to the colours they are named after. This is deliberate: DemonEye uses a WS2814F, which takes its data in a different order.

| Data byte | WS2814B output | LED colour |
|---|---|---|
| 1 | OUTR (pin 1) | Red |
| 2 | OUTG (pin 2) | White |
| 3 | OUTB (pin 3) | Blue |
| 4 | OUTW (pin 4) | Green |

## Heat

**Full brightness is not sustainable in a hot headlamp.** The LED datasheet allows no current above an 85 °C board temperature, and the board has only still air to cool it.

Estimated highest continuous brightness:

| Air temperature | White only | All colours |
|---|---|---|
| 70 °C | 24% (17-32) | 10% (7-14) |
| 50 °C | 55% (40-75) | 24% (17-32) |
| 25 °C | 94% (68-100) | 40% (29-55) |

These are hand estimates and have not been measured. Plan on the low end, because the board lies flat with its back facing down, which traps warm air.

- **Set a brightness limit in WLED**, and make sure it survives a reset. The board has no temperature sensor.
- WLED's limiter works from estimated current, not temperature, and counts all four colours as equal. White draws over twice as much as each other colour, so set the limit from measurements.
- With every colour at full brightness, worst-case input current could reach 3.1-3.6 A. That is above the connector's rating of about 3 A.

## Brightness rules

The US rule for daytime running lights (FMVSS 108, 2017 edition) requires at least 500 cd straight ahead and no more than 3,000 cd anywhere in the beam. This board has not been measured against it. The result depends on the headlamp's light bar, so test it in place and fully warmed up.

## Before ordering

- [ ] **Do this first:** open the headlamp and confirm the connector lines up with the opening in the light bar. Do not order until this is checked. Its centre is 9.4 mm from LED 7 towards LED 8, and 13.2 mm from the line of LEDs
- [ ] Combine both DRL boards and the DemonEye board into one panel, with one set of Gerbers, one BOM and one placement file. JLCPCB's minimum assembly order is 2, and one combined design tends to cost less than separate orders. Both designs are 1.6 mm, single-layer aluminium
- [ ] In the combined BOM, give each LCSC number one line only, because each reel loaded costs extra. Checked 26 December 2026: no value and size uses two different part numbers across the boards. Check again if parts change
- [ ] Generate the Gerbers, BOM and placement file from the combined panel

### To verify on the first board

- [ ] The colours, by sending red, green, blue and white from WLED
- [ ] LED current for white and for each colour, and total input current
- [ ] Board, LED and converter temperature against brightness, starting low
- [ ] Air temperature inside the closed headlamp
- [ ] Light output against the rule above

## Version history

| Version | Notes |
|---|---|
| v0.5.0.0 | July 2026 design with five converters. Colours do not match DemonEye, and the LED resistors are overloaded; do not use |
| v0.6.0.0 | Outputs remapped to match DemonEye, larger LED resistors, brighter white and colours, converted to KiCad 10 |

## Files

| Path | Contents |
|---|---|
| `GR86_DRL.kicad_pro` | KiCad 10 project; open this one |
| `GR86_DRL.kicad_sch` | Top schematic, with one `DRL.kicad_sch` sheet for each board |
| `WS2814_RGBW_LED.kicad_sch` | One LED circuit, used 22 times |
| `TPSM33620_5V4_1A.kicad_sch` | One converter, used 10 times |
| `LMR51460F-Q1_5V4_6A_Buck_Converter.kicad_sch` | Earlier converter design, not used |
| `GR86_DRL.kicad_pcb` | Both boards on one panel |
| `GR86_DRL.kicad_dru` | Extra design rule. Keep it with the project |
| `GR86_DRL.kicad_sym`, `GR86_DRL.pretty/` | Symbol and footprints made for this project |
| `GR86_DRL_Design_Summary.md` | Detailed design notes, calculations and full parts list |

## License

Copyright (c) 2026 Robert Kean

This source describes Open Hardware and is licensed under the CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W v2). You may use, modify and distribute it, and make products from it, under the terms of that licence. See [LICENSE](LICENSE) for the full text.

This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE. See the licence for the applicable conditions.

SPDX-License-Identifier: `CERN-OHL-W-2.0`

Source location: <https://github.com/rhkean/kicad_GR86_DRL>

This project is not affiliated with or endorsed by Toyota.
