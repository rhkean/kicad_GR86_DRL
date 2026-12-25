# GR86 Lighting Boards — Combined Design Summary
*DRL sections updated 25 December 2026 to match the July 2026 schematic and board (five TPSM33620-Q1 converters per board), with a new board-level thermal budget. DemonEye sections unchanged since July 2026 — merged from separate DRL and DemonEye design documents. Vehicle context, OEM reverse-engineering, and shared circuit topology consolidated into one location; board-specific sections reference back to it rather than duplicating. Two open architectural questions surfaced during the merge are flagged inline — see [Merge Notes / Open Questions](#merge-notes--open-questions) at the end.*
 
---
 
## Table of Contents
 
- [Project Overview](#project-overview)
- [Vehicle Context](#vehicle-context)
  - [OEM Electrical Measurements](#oem-electrical-measurements-direct-on-vehicle)
- [OEM Driver Board Reverse Engineering](#oem-driver-board-reverse-engineering)
  - [8-Pin Input Connector (Driver Board ↔ Vehicle Harness)](#8-pin-input-connector-driver-board--vehicle-harness)
  - [4-Pin Output Connector (Driver Board ↔ DRL LED Board)](#4-pin-output-connector-driver-board--drl-led-board)
  - [OEM Reverse Polarity Protection](#oem-reverse-polarity-protection)
  - [MAX16833C Thermal Parameters (OEM Thermal Anchor)](#max16833c-thermal-parameters-oem-thermal-anchor)
- [Shared Circuit Building Blocks](#shared-circuit-building-blocks)
  - [BCR421UFDQ / CSD25501F3 Constant-Current Channel Topology](#bcr421ufdq--csd25501f3-constant-current-channel-topology)
  - [QLSP06RGBXWAJ LED Package](#qlsp06rgbxwaj-led-package)
- [Part 1 — DRL Replacement Board](#part-1--drl-replacement-board)
  - [Power Architecture](#power-architecture-drl)
  - [Thermal Budget (DRL)](#thermal-budget-drl)
  - [Buck Converter Design](#buck-converter-design)
  - [LED Circuit Architecture (DRL)](#led-circuit-architecture-drl)
  - [Protection Components (DRL)](#protection-components-drl)
  - [Interface Connector (DRL)](#interface-connector-drl)
  - [PCB Specification (DRL)](#pcb-specification-drl)
  - [Key Design Decisions Log (DRL)](#key-design-decisions-log-drl)
  - [Complete BOM (DRL)](#complete-bom-drl)
- [Part 2 — DemonEye Board](#part-2--demoneye-board)
  - [Overview](#overview-demoneye)
  - [Power Architecture (DemonEye)](#power-architecture-demoneye)
  - [Constant Current Channel Design (DemonEye)](#constant-current-channel-design-demoneye)
  - [Thermal Management (DemonEye)](#thermal-management-demoneye)
  - [Component Summary / BOM (DemonEye)](#component-summary--bom-demoneye)
- [WLED / Control Architecture (Shared)](#wled--control-architecture-shared)
- [Open Items / Pending (Both Boards)](#open-items--pending-both-boards)
- [Merge Notes / Open Questions](#merge-notes--open-questions)
- [Reference Documents](#reference-documents)
---
 
## Project Overview
 
Two custom lighting boards for a 2024 Toyota GR86 MT Premium with Performance Package, both tapping power and (for DemonEye) control signals from the same OEM headlamp driver board connector:
 
1. **DRL Replacement Board** — replaces the OEM DRL (Daytime Running Light) board. About 300mm × 35mm, tapered, 11 × QLSP06RGBXWAJ RGBW LEDs at 1040 mil (26.416mm) pitch (fixed by lens refractor geometry), driven by a WS2814B/BCR421UFDQ/CSD25501F3 architecture from an existing ESP32-S3/WLED system.
2. **DemonEye Board** — small supplementary decorative light. Aluminum-core PCB, target 15mm×15mm LED/mounting area (overall board closer to 15.5mm×35mm including connector), 3 × QLSP06RGBXWAJ RGBW LEDs wired in series per channel, driven by a single WS2814F/BCR421UFDQ/CSD25501F3 architecture, same WLED control system as DRL.
Both boards share the same LED part, the same constant-current regulation topology (BCR421UFDQ + CSD25501F3), and — per current understanding — the same vehicle power tap point. See [Shared Circuit Building Blocks](#shared-circuit-building-blocks) for the common topology, and [Merge Notes / Open Questions](#merge-notes--open-questions) for an open question about DemonEye's power tap that surfaced during this merge.
 
---
 
## Vehicle Context
 
- **Vehicle:** 2024 Toyota GR86 MT Premium with Performance Package
- **OEM DRL:** 11 white LEDs in series, driven by a boost converter on the headlamp driver board
- **Headlamp Driver IC:** MAX16833CAUE/V+ (Maxim/Analog Devices, 16-pin TSSOP-EP, frequency dithering C variant, AEC-Q100)
  - Datasheet: https://www.analog.com/media/en/technical-documentation/data-sheets/MAX16833-MAX16833G.pdf
- **OEM LED current:** ~307mA (calculated from 2× 1.3Ω sense resistors in parallel = 0.65Ω, VSENSE = 200mV, VICTRL > 1.4V confirmed) — see [OEM Electrical Measurements](#oem-electrical-measurements-direct-on-vehicle) for directly-measured values, which run lower than this calculated figure under default conditions
- **OEM boost converter inductor:** 2.2µH (marked "2R2" on driver board)
- **Power supply line:** Relay-switched 12-14.4V DC — confirmed not PWM at the supply level, not electronically dimmable via the supply itself (GR86 wiring data + Google search)
- **Wiring diagram confirms CLL runs straight from the vehicle fuse box (F/B)** — no upstream voltage clamping or regulation between the alternator/battery and this connector. A fuse protects against overcurrent only, not overvoltage. **Design implication: this line is exposed to genuine ISO 16750-2 load-dump transients; both boards' protection must be sized for that, not for a pre-clamped/reduced-voltage line.**
- **Headlamp enclosure:** Sealed plastic housing, ~70°C worst-case internal ambient, no conductive thermal path to external metal
- **Vertical clearance above PCB:** 8.64mm (measured) — applies to the DRL board's headlamp-enclosure location; DemonEye's mounting location/clearance not yet documented
### OEM Electrical Measurements (direct, on-vehicle)
 
| Measurement | Value | Condition |
|---|---|---|
| CLL pin voltage | 12.08V | Engine off |
| CLL pin voltage | 14.1V | Engine running |
| DRL pin voltage | 0.18V | LEDs ON (DRL mode active) |
| OEM LED string current | ~11.6mA (11.6mV across 1Ω shunt) | Default/low state (DRL pin not driven) |
| OEM LED string current | ~250mA | DRL pin pulled up to CLL potential |
| Voltage across all 11 LEDs (series) | 27.2V | Default/low state |
| Voltage across all 11 LEDs (series) | 32V | DRL pin pulled to CLL (full-brightness state) |
| Single LED Vf | 2.477V | Default/low state |
| Single LED Vf (calculated, 32V/11) | ~2.909V | Full-brightness state |
| LED+ wire gauge | 24AWG | — |
 
**Key finding — CLL is the actual power supply, DRL is a control/enable signal, not a power conductor:** CLL reads clean battery-range voltage in both engine states, consistent with an always-hot supply. DRL reads near-zero (0.18V) when DRL mode is active, and pulling DRL up to CLL potential increased LED current from ~11.6mA to ~250mA (close to the originally-calculated ~307mA sense-resistor figure) and brightened the LEDs visibly. This is consistent with DRL driving a transistor gate/base that selects between two current-reference states on the MAX16833C (a low/dim default vs. full DRL brightness) — the same pattern already documented for R+/R- → PWMDIM, just a second, separate control input. **The exact downstream circuit DRL feeds into is not confirmed** (traced to run under a metal shield toward the MAX16833C region; a wide, shielded trace from the input connector was also found in this area, more likely to be the CLL power path than DRL's signal path, but this hasn't been fully traced).
 
**Confirmed:** CLL remains active with headlights off (board and LEDs stayed powered) — consistent with, and necessary for, correct DRL function, since daytime running lights are meant to be on precisely when headlights are off.
 
**Practical implication:** the current/Vf figures above were read on a DC multimeter, which reports average current — if the MAX16833C internally PWM-dims the LED string (independent of the DC-clean CLL supply), these readings would not distinguish that from genuine continuous current. Not yet confirmed with a scope. Treat the ~250mA figure as consistent with, but not a precise replacement for, the original ~307mA sense-resistor calculation.
 
---
 
## OEM Driver Board Reverse Engineering
 
### 8-Pin Input Connector (Driver Board ↔ Vehicle Harness)
 
| Pin | Label | Function |
|-----|-------|----------|
| 1 | CLL | Main power relay — headlights. **Confirmed by direct measurement to be the actual battery-range power supply (12.08V rest / 14.1V running, present regardless of DRL state) ← 12V power tap for the DRL replacement board (corrected from DRL pin — see Vehicle Context / OEM Electrical Measurements)** |
| 2 | DRL | Main power relay — DRL. **Confirmed by direct measurement to be a low-current control/enable signal, not a power conductor** (reads 0.18V when DRL mode is active; not connected to the DRL replacement board) |
| 3 | GND | Ground |
| 4 | TRN | Turn signal input |
| 5 | GND | Ground |
| 6 | PO | Disconnection detect |
| 7 | LA | Side marker anode |
| 8 | LK | Side marker cathode |
 
### 4-Pin Output Connector (Driver Board ↔ DRL LED Board)
 
| Pin | Label | Function | Replacement Board |
|-----|-------|----------|-------------------|
| 1 | LED+ | Boost converter output (~35V CC) | **Not connected** |
| 2 | LED- | LED string return (common with R-) | **Not connected** |
| 3 | R+ | PWMDIM control circuit | **Not connected** — see note below |
| 4 | R- | Common ground with LED- | **Not connected** |
 
**R+/R- Circuit Finding:** Tracing confirmed R+ connects through a 2kΩ → 20kΩ (R10) network to a transistor, then via 15kΩ (R17) to the PWMDIM pin of the MAX16833C. PWMDIM has a 75kΩ pull-down to GND. The OEM 1.3kΩ resistor across R+/R- raises PWMDIM to enable the boost converter.
 
**Key Decision:** The 1.3kΩ resistor is **intentionally omitted** from the DRL replacement board. This holds PWMDIM low via the 75kΩ pull-down, permanently disabling the MAX16833C boost converter and preventing any ~35V output from the LED+ pin.
 
**LED- and R-** are internally connected on the driver board — confirmed by continuity check.
 
### OEM Reverse Polarity Protection
 
The OEM DRL board uses a **S4PJ-style** (Vishay, 4A rectifier, TO-277A/SMPC flat leadless package, AEC-Q101) part in series with the LED+ line for reverse polarity protection, read from the physical part marking. This is replicated on the DRL replacement board on the Vbat input line using **AS4PJHM3_A/H** — confirmed as the correct orderable Vishay part number from the KiCad schematic (D2), superseding the earlier informal "S4PJHM3_B" reference derived from the marking.
 
### MAX16833C Thermal Parameters (OEM Thermal Anchor)
 
| Parameter | Value |
|-----------|-------|
| Tj max | 150°C |
| Thermal shutdown | 160°C (resumes at 150°C) |
| RθJA (16-pin TSSOP-EP) | 38.3°C/W |
| Continuous Pd at 70°C ambient | 2089mW |
| Architecture | Controller + external FET + external inductor (distributed dissipation) |
 
**Significance:** This is an existence proof that a 150°C Tj part with distributed dissipation architecture can operate reliably in this exact sealed headlamp enclosure. It does not validate the DRL board's total heat: the OEM LED string takes at most about 8W (250mA × 32V), and its converter is on a separate board. See [Thermal Budget (DRL)](#thermal-budget-drl).
 
---
 
## Shared Circuit Building Blocks
 
Both boards use the same LED part and the same constant-current channel topology. This section documents that shared design once; both board-specific sections below reference it rather than repeating it.
 
### BCR421UFDQ / CSD25501F3 Constant-Current Channel Topology
 
```
Rail ─────────────────────────────────────────┐
                                                │
                                          LED Anode (×4 channels)
                                                │
                                          LED Cathode
                                                │
                                     BCR421UFDQ OUT pin
                                                │
                                          Rext to GND
                                     BCR421UFDQ GND ─── GND
 
WS2814x OUTx ──── CSD25501F3 Gate
Rail ──────────── CSD25501F3 Source (internal 10kΩ RC clamp pulls Gate to Source when OUTx = Hi-Z)
                  CSD25501F3 Drain ──── BCR421UFDQ EN pin
```
 
**Signal inversion logic:**
- WS2814x OUTx **sinks** ~1.2mA → Gate pulled to 0V → Vgs = -(rail voltage) → PFET **ON** → EN pulled high → LED current flows
- WS2814x OUTx **Hi-Z** → 10kΩ RC pulls Gate to Source (rail voltage) → Vgs = 0V → PFET **OFF** → EN = 0V → LED off
- WS2814x needs to sink ~1.2mA (rail/10kΩ RC) — well within 16.5mA sink capability ✅ (confirmed for both WS2814B on DRL and WS2814F on DemonEye — see [Part 2](#constant-current-channel-design-demoneye) for WS2814F-specific VDD/sink-current confirmation)
- CSD25501F3 Vgs(th) = -0.75V typ, -1.05V max — rail-level Vgs on both boards provides large margin ✅
- CSD25501F3 Vds max = -20V — both boards' rail voltages (5.4V on DRL, 12V on DemonEye) provide adequate margin ✅
**BCR421UFDQ REXT formula:**
$$R_{EXT} = \frac{R_{INT} \times R_{parallel}}{R_{INT} - R_{parallel}}, \quad R_{parallel} = \frac{V_{DROP}}{I_{OUT}}$$
 
Where $R_{INT}$ = 95Ω typ, $V_{DROP}$ = 0.95V typ (datasheet spec, 10mA test condition — used here specifically for the REXT-setting formula, which is a different application than headroom/margin checking below).
 
**The formula overestimates at higher currents.** The datasheet lists only 150mA typ at 5.1Ω, where the formula gives 196mA. Above roughly 50mA, use the datasheet's REXT vs. IOUT curve. $V_{DROP}$ is also the voltage across Rext, so Rext dissipates about $V_{DROP}^2/R_{EXT}$ and must be rated for it.
 
**BCR421UFDQ headroom/margin checking — separate spec, do not confuse with the above:** the applicable spec for checking whether a channel has enough voltage headroom to stay in regulation at real operating currents ($I_{OUT}$ > 18mA, true for every channel on both boards) is $V_{OUT(MIN)}$ = 1.4V typ — **not** the 0.95V $V_{DROP}$ figure used in the REXT formula above. These are two distinct datasheet specs used for two distinct purposes; see [Merge Notes / Open Questions](#merge-notes--open-questions) for a flag on making sure this distinction is applied consistently everywhere it's used.
 
### QLSP06RGBXWAJ LED Package
 
| Parameter | Value |
|-----------|-------|
| Manufacturer | QueLighting |
| Package | 3030 ceramic substrate, 3.0×3.0×1.8mm |
| Max current | 300mA DC per channel |
| Max junction temp | 120°C |
| View angle | >120° |
| Total Power Dissipation | 3600mW @ Ta=25°C (used for $R_{th(JA)}$ derivation — see [DemonEye Thermal Management](#thermal-management-demoneye)) |
 
**Electrical Specifications (at 250mA test condition, Ta=25°C):**
 
| Channel | Vf Typ (V) | Vf Min (V) | Vf Max (V) | Flux Typ (lm) | Wavelength |
|---------|-----------|-----------|-----------|--------------|-----------|
| Red | 2.2 | 2.0 | 2.6 | 37 | 620-625nm |
| Green | 3.2 | 2.8 | 3.6 | 52 | 520-530nm |
| Blue | 3.2 | 2.8 | 3.6 | 10.4 | 450-460nm |
| White | 3.2 | 2.8 | 3.6 | 50 | 2700-7000K |
 
---
 
## Part 1 — DRL Replacement Board
 
### Power Architecture (DRL)
 
**Power Tap Source:** CLL pin (pin 1) on 8-pin input connector → replacement board Vbat input.
 
**Corrected from an earlier plan to tap the DRL pin (pin 2).** Direct electrical measurement showed DRL reads near-zero voltage (0.18V) when DRL mode is active and is not a power conductor — see [Vehicle Context / OEM Electrical Measurements](#oem-electrical-measurements-direct-on-vehicle). CLL is confirmed as clean, battery-range voltage present regardless of DRL state, and per the vehicle wiring diagram runs straight from the fuse box with no upstream clamping — so it carries full ISO 16750-2 transient/load-dump exposure, same as any raw battery-derived automotive line.
 
**Do NOT tap LED+** — the MAX16833C is a constant-current boost converter source. A CC source driving a CV buck converter input causes fundamental control loop incompatibility and potential device damage.
 
**CLL line protection chain (in order from connector):**
1. **Reverse polarity:** AS4PJHM3_A/H series rectifier (4A, AEC-Q101, TO-277A)
2. **Transient suppression:** Vishay T15B22AHM3/I TVS (1500W, 18.8V standoff, 30.6V clamp, AEC-Q101, DO-221AA, 185°C Tj)
3. **Input capacitors, at each converter:** 10µF/50V X7S 1210 + 100nF/50V X7R 0402
4. **Buck converters:** 5× TPSM33620-Q1 per board, each supplying two or three LED circuits
 
| Converter (right / left board) | Rail | LEDs |
|---|---|---|
| U156 / U256 | +PS1 | 1, 2 |
| U157 / U257 | +PS2 | 3, 4 |
| U158 / U258 | +PS3 | 5, 6, 7 |
| U159 / U259 | +PS4 | 8, 9 |
| U160 / U260 | +PS5 | 10, 11 |
 
**Current budget at 100% PWM, per board.** "Curve" uses the BCR421 datasheet curve and is the expected value. "Formula" uses the REXT formula and is kept as an upper bound for sizing.
 
| | Curve | Formula |
|---|---|---|
| White, per LED | ~175mA | 247.5mA |
| Red / green / blue, per LED, each | ~70mA | 83mA |
| WS2814B + BCR421 enable current, per LED | ~15mA | ~15mA |
| Two-LED converter, all channels | 0.80A | 1.02A |
| Three-LED converter (PS3), all channels | 1.20A | 1.53A |
| **Board total at 5.4V, all channels** | **4.4A** | **5.6A** |
| Board total at 5.4V, white only | 2.0A | 2.8A |
| 12V input current, all channels (14.1V / 12.08V) | 2.0A / 2.3A | 2.5A / 3.0A |
 
**Wire sizing:** 18AWG was specified for the original connector. The JST PA contacts now used take smaller wire and are rated about 3A, so confirm both against the contact datasheet. **Fuse:** 5A protects 18AWG; recheck it if the wire gets smaller.
 
### Thermal Budget (DRL)
 
**Conclusion: total board heat is the limit, not the converters. Full brightness is not sustainable at 70°C, and brightness must be limited.** These are hand estimates, good to about ±35%, and need confirming on a prototype.
 
**Limit used: 85°C board temperature.** The LED datasheet allows full current up to 85°C board temperature and none above it. The manufacturer's QLSP06RGBXWAJ-274 datasheet and LCSC's QLSP06RGBXWAJ datasheet both show this limit. At a 70°C enclosure temperature, that leaves only 15°C of rise.
 
**Heat produced, per board, at 100% PWM and 14.1V in:**
 
| Source | White only (curve) | All channels (curve) | All channels (formula) |
|---|---|---|---|
| LEDs (electrical, typ Vf) | 6.2W | 12.8W | 16.6W |
| BCR421s, Rext and logic | 4.7W | 11.0W | 13.9W |
| Buck converters (5) | 0.9W | 2.1W | 2.9W |
| Input rectifier (~0.8V) | 0.7W | 1.6W | 2.0W |
| **Total input** | **12.5W** | **27.5W** | **35.3W** |
| **Heat left in the board** (20% of LED power leaves as light) | **11.3W** | **25.0W** | **32.0W** |
 
**Heat the board can shed.** Board area is about 87cm² per side. With no conductive path out, both faces cool only by still air and radiation, assumed at 11W/m²K (range 8-15). That gives about 5.2°C/W board to air (3.8-7.2).
 
| | White only (curve) | All channels (curve) | All channels (formula) |
|---|---|---|---|
| Estimated rise at 100% PWM | 59°C (43-81) | 131°C (96-180) | 168°C (123-231) |
| Highest duty for 85°C board, 70°C air | **25%** (18-35) | **11%** (8-16) | 9% (6-12) |
| Highest duty for 85°C board, 50°C air | 59% (43-81) | 27% (19-36) | 21% (15-28) |
| Highest duty for 85°C board, 25°C air | about 100% (74-100) | 46% (33-62) | 36% (26-49) |
 
In heat terms, the board can shed about 3W at 70°C, 7W at 50°C and 11W at 25°C. The large rises show that those settings are not usable; they are not predictions, because the parts would shut down or fail first.
 
**What this means:**
- The WLED power limit must be set, and it must hold if the controller resets or loses its settings. The board has no temperature sensor, so nothing on it reduces brightness as it heats up, apart from the BCR421's small current drop (-0.2%/°C).
- A conductive path to metal, or a larger finned area, would raise the limit more than any component change.
- Lowering the 5.4V rail would help. The BCR421s and Rext turn about 40% of the rail power into heat, but green, blue and white can need up to 3.6V + 1.4V = 5.0V, so there is little room.
- The 70°C enclosure figure matters a great deal. Measure it with the board fitted.
- **Mounting:** the board lies flat with the LEDs facing up into a light bar that turns the output 90°, inside a fully enclosed plastic housing. The back faces down, which traps warm air, so plan on the low end of the ranges above (about 18% white at 70°C). Assume no fan.
- The board outline matches the mounting area, so nothing can extend past its edge. Any heatsink must fit under the board, within the outline, where it helps only modestly. The depth available there is still to be measured.
 
**Converter temperature.** TPSM33620-Q1, limit 150°C, shutdown 168°C typ:
 
| | Two-LED | Three-LED (PS3) |
|---|---|---|
| Load, all channels (curve / formula) | 0.80A / 1.02A | 1.20A / 1.53A |
| Assumed efficiency | 92% | 91% / 90% |
| Loss | 0.38W / 0.48W | 0.64W / 0.92W |
| Rise above the board, at ~20°C/W | 8-10°C | 13-18°C |
| **Junction with the board at 85°C** | **~95°C** | **~98-103°C** |
 
- 20°C/W is TI's junction-to-board figure (16.3°C/W) plus an allowance for the board's insulating layer.
- TI plots full efficiency curves only for 3.3V output. The values above are estimates from TI's 93.2% peak at 12V in, 5V out.
- With the board held to 85°C, the converters have more than 45°C of margin.
 
**BCR421 temperature.** White dissipates about 0.39W (0.46W at minimum Vf). At 35°C/W junction to lead, that is about 14-16°C above the board, so about 100°C with the board at 85°C.
 
**Rext is overloaded and must change before ordering:**
 
| | Fitted part | Rating | Dissipation at 100% PWM (curve / 0.95V formula) |
|---|---|---|---|
| White, 4.02Ω 0402 | RMCF0402FT4R02 | 62.5mW | **113mW / 225mW** |
| Colours, 13Ω 0402 | AC0402FR-0713RL | 62.5mW | 49mW / 69mW |
 
The white resistor is 1.8 to 3.6 times over its rating, before any derating for heat. A 0.5W part is the target for white. The colour resistors are marginal, so a 0.125W or larger part is the safe choice. Both need larger footprints than 0402 or a high-power part.
 
### Buck Converter Design
 
**Five TPSM33620-Q1 modules replace the single 6A LMR51460F-Q1 of the earlier design.** The old schematic sheet is still in the repository but is not used.
 
| Parameter | Value | Notes |
|-----------|-------|-------|
| Module | TPSM33620S5QRDNRQ1 | 3-36V in (40V absolute max), 2A, AEC-Q100, inductor and boot capacitor built in |
| Quantity | 5 per board, 10 per panel | |
| Vout | 5.42V | 1V × (1 + 44.2k/10k) |
| Rfbt / Rfbb | 44.2kΩ / 10kΩ, 1%, 0201 | In parallel 8.2kΩ, inside TI's 5-10kΩ range for adjustable mode |
| Cff | 10pF C0G 0201 | TI's recommended value |
| Cin | 10µF/50V X7S 1210 + 100nF/50V 0402 | TI minimum is 4.7µF + 100nF |
| Cout | 2× 22µF/16V X7R 1210 + 100nF 0402 | TI recommends 2× 22µF |
| Cvcc | 1µF/25V X7R 0603 | TI's recommended value |
| Switching frequency | 2.2MHz, fixed | Spread spectrum built in |
| MODE/SYNC | GND | Auto mode: reduces frequency at light load |
| EN | Tied to VIN | Always on |
| PGOOD | GND | Unused, allowed by TI |
 
- **S3 or S5:** either works. The suffix only sets the fixed voltage used without a divider (3.3V or 5V). The schematic value says S3, while the MPN and LCSC number are for the S5. If ordering the S3, use its own LCSC number.
- **Why five modules:** the heat is spread along the board, each 5.4V rail is short, and there is no tall external inductor.
- **Load margin:** the most heavily loaded module (PS3) needs 1.2-1.5A of its 2A rating.
- **Load dump:** the TVS clamps at 30.6V, below the module's 36V operating limit.
 
### LED Circuit Architecture (DRL)
 
Per-channel topology, signal inversion logic, and the BCR421UFDQ REXT formula are documented once in [Shared Circuit Building Blocks](#bcr421ufdq--csd25501f3-constant-current-channel-topology) — this section covers only DRL-specific values.
 
**Current Setting (BCR421UFDQ Rext):**
 
| Channel | Rext | Formula (R_INT = 95Ω, 0.95V) | Expected from datasheet curve | BCR421 Pd at minimum Vf (curve / formula) |
|---------|------|------|------|------|
| White | 4.02Ω | 247.5mA | ~175mA | 0.46W / 0.65W |
| Red | 13.0Ω | 83mA | ~70mA | 0.24W / 0.28W |
| Green | 13.0Ω | 83mA | ~70mA | 0.18W / 0.22W |
| Blue | 13.0Ω | 83mA | ~70mA | 0.18W / 0.22W |
 
Pd here includes the power in Rext. The curve values were read by eye from the BCR420UFD/BCR421UFD datasheet (DS38588), whose Rext curve is drawn for the BCR420U; both parts share the same 150mA figure at 5.1Ω. Measure the real current on a prototype. White would need a lower Rext to reach 250mA, but the [thermal budget](#thermal-budget-drl) does not support that at 70°C anyway.
 
All values are within the BCR421UFDQ's 1.3-1.7W package ratings, which are for FR4 at 25°C. **Use 1% tolerance resistors.** The fitted Rext parts are under-rated for power; see the thermal budget.
 
**RGB channel rationale:** white and the three colours together were chosen to draw about equal current. By the datasheet curve, the colours draw slightly more (210mA against 175mA per LED).
 
**Per-Package BOM (×11 total packages):**
 
| Component | MPN | Qty |
|-----------|------------|-----|
| RGBW LED | QLSP06RGBXWAJ | 1 |
| LED Controller | WS2814B | 1 |
| CCR | BCR421UFDQ-7 | 4 |
| PFET | CSD25501F3 | 4 |
| Rext White 4.02Ω 1% 0402 | RMCF0402FT4R02 — **under-rated, replace** | 1 |
| Rext RGB 13.0Ω 1% 0402 | AC0402FR-0713RL — marginal | 3 |
| BCR421 EN series resistor 100Ω 0402 | AC0402FR-07100RL | 4 |
| WS2814B VDD series resistor 100Ω 0402 | AC0402FR-07100RL | 1 |
| WS2814B VDD capacitor 100nF/50V 0402 | GCM155R71H104KE02D | 1 |
| Rail capacitor 1µF/25V X7R 0603 | GCM188R71E105KA64D | 1 |
 
**Board Totals (11 packages):**
 
| Component | Total Qty |
|-----------|----------|
| QLSP06RGBXWAJ | 11 |
| WS2814B | 11 |
| BCR421UFDQ | 44 |
| CSD25501F3 | 44 |
| Rext 4.02Ω | 11 |
| Rext 13.0Ω | 33 |
| 100Ω (BCR421 EN and WS2814B VDD) | 55 |
| 100nF (WS2814B VDD) | 11 |
| 1µF (LED rail) | 11 |
 
### Protection Components (DRL)
 
| Component | MPN | Manufacturer | Function | Key Specs |
|-----------|------------|--------------|----------|-----------|
| Reverse polarity | AS4PJHM3_A/H | Vishay | Series rectifier on Vbat | 4A, AEC-Q101, TO-277A, same as OEM |
| TVS | T15B22AHM3/I | Vishay | Input transient suppression | 1500W, VRWM=18.8V, VC=30.6V, AEC-Q101, DO-221AA, 185°C Tj |
| ESD (data line) | SZESD7241N2T5G | onsemi | WS2814B data input ESD protection | AEC-Q101, VRWM=24V, CJ=1.0pF max |
 
**TVS Selection Notes:**
- Clamp voltage 30.6V is 5.4V below the TPSM33620-Q1 operating limit (36V) and 9.4V below its absolute maximum (40V) ✅
- 185°C Tj max — highest available in this class ✅
- Available via DigiKey marketplace order through JLCPCB ✅
- AEC-Q101 /I suffix confirmed ✅
**Topology Verification — D1 (rectifier) / D2 (TVS) Series Order:**
 
D1 is placed upstream of D2 (connector → D1 → node → D2 shunt to GND). This order is deliberate and required for reverse-polarity protection to function:
 
- **Reverse-battery fault path:** with the connector reversed, board GND carries the reversed battery potential. Current flows GND → D2 anode → D2 (forward-biased, conducts like a standard diode) → node → D1 cathode, where it is **blocked** by D1 (reverse-biased looking back toward the connector). D1 is what breaks the fault loop; if the TVS were placed upstream of D1 instead, there would be no diode in the path to block reverse conduction at all.
- **Consequence — normal-polarity load dump:** because D2 sits downstream of D1, a load-dump transient on Vbat passes *through* D1 (forward-biased, conducting) on its way to D2's clamp action. D1 must survive the full TVS clamp current, not just steady-state forward current.
- **Verified, not just assumed:**
  - T15B22A rated peak pulse surge current (IPPM, 10/1000µs waveform): **50.7A** (cross-checked: PPPM/VC = 1500W/30.6V ≈ 49A, consistent)
  - AS4PJHM3 rated surge current (IFSM, S4P-series family datasheet): **100A @ 10ms single half-sine**
  - D1 comfortably exceeds the ~51A it needs to pass, with the actual pulse duration (1ms, per TVS's 10/1000µs waveform) 10x shorter than the diode's rated 10ms test condition — less thermal energy than the diode's rated point, not more.
  - Not yet done: rigorous I²t energy comparison (rather than peak-current-vs-peak-current) — datasheet doesn't give AS4PJHM3 a surge curve at exactly 1ms, so this is a reasonable-margin check, not a fully rigorous one.
### Interface Connector (DRL)
 
The DRL board uses a **JST PA 2.0mm 1×04** surface-mount header (BM04B-PASS), CN101 on the right board and CN201 on the left. It replaces the DuraClik header of the earlier design, **and the pin order is different**. The OEM harness has no data conductor.
 
| Pin | Signal | Notes |
|-----|--------|-------|
| 1 | GND | |
| 2 | $\text{+V}_{BAT}$ | From the CLL pin on the driver board |
| 3 | DATA | WS2814B data from WLED/ESP32-S3 |
| 4 | GND | |
 
Build the harness from this table, not from an older copy of this document. The data line passes through a 0Ω 0805 link (R101/R201).
 
### PCB Specification (DRL)
 
| Parameter | Value |
|-----------|-------|
| Layers | 1 (single-layer aluminum PCB) |
| Substrate | Aluminum 1060, 1.6mm |
| Size | About 300mm × 35mm, tapered; about 87cm² per side |
| Panel | One right and one left board, 312.7mm × 85.8mm including rails |
| Copper weight | 1oz |
| Dielectric thermal conductivity | 1 W/mK |
| Dielectric thickness | 0.11-0.15mm |
| Manufacturer | JLCPCB |
| Max component height | 8.64mm (measured headlamp clearance) |
| Component strategy | MLCCs only — no electrolytic caps |
 
### Key Design Decisions Log (DRL)
 
| Decision | Choice | Rationale |
|----------|--------|-----------|
| LED current — White | 4.02Ω Rext | Formula gives 247.5mA; about 175mA expected from the datasheet curve |
| LED current — RGB | 13.0Ω Rext | Formula gives 83mA; about 70mA expected from the datasheet curve |
| Supply voltage | 5.42V (44.2kΩ/10kΩ) | Worst case 5.4-3.6 = 1.8V across the BCR421, above its 1.4V minimum; lower than 5.5V reduces BCR421 heat |
| Buck converter | 5× TPSM33620-Q1 | Replaced the single LMR51460F-Q1: spreads heat, keeps 5.4V runs short, no tall inductor, built-in spread spectrum |
| Input capacitors | 10µF/50V + 100nF/50V per converter | 50V parts cover the 30.6V clamp; the earlier 25V parts did not |
| Output capacitors | 2× 22µF/16V + 100nF per converter, 1µF per LED | Follows TI's recommendation |
| PGOOD | GND | Unused, allowed by TI |
| Brightness limit | Required, value to be set by test | See [Thermal Budget (DRL)](#thermal-budget-drl) |
| 1.3kΩ R+/R- resistor | Omitted | Deliberately disables MAX16833C via PWMDIM pull-down |
| Power tap | CLL relay pin (8-pin connector pin 1) — **corrected from DRL pin (pin 2)** | DRL confirmed by direct measurement to be a low-current control/enable signal (0.18V when active), not a power conductor; CLL confirmed clean battery-range voltage (12.08V/14.1V) regardless of DRL state. CC→CV incompatibility still prevents LED+ tap |
| PCB type | Single-layer aluminum | Thermal management; no height for tall components |
| TVS | Vishay T15B22AHM3/I | AEC-Q101, 185°C Tj, 30.6V clamp (5.4V below the TPSM33620-Q1 36V operating limit), marketplace via JLCPCB |
| Reverse polarity | AS4PJHM3_A/H | AEC-Q101, same package/specs as OEM — proven in this application; corrected from initial "S4PJHM3_B" read off OEM part marking |
| ESD data line | SZESD7241N2T5G | AEC-Q101, 1.0pF max — minimal data signal impact |
 
### Complete BOM (DRL)
 
*Regenerated from the KiCad schematic, 25 December 2026. Quantities are per board; double them for a panel.*
 
**Protection & Power Input:**
 
| Component | MPN | Manufacturer | LCSC | Qty |
|-----------|------------|--------------|------|-----|
| Reverse polarity rectifier | AS4PJHM3_A/H | Vishay | C6125239 | 1 |
| TVS diode | T15B22AHM3/I | Vishay | C20038291 | 1 |
| ESD protection (data) | SZESD7241N2T5G | onsemi | C604770 | 1 |
| Data link 0Ω 0805 | AC0805FR-070RL | YAGEO | C174076 | 1 |
 
**Buck Converters (×5):**
 
| Component | MPN | Manufacturer | LCSC | Qty |
|-----------|------------|--------------|------|-----|
| Buck module | TPSM33620S5QRDNRQ1 | Texas Instruments | C51956999 | 5 |
| Rfbt 44.2kΩ 1% 0201 | AC0201FR-0744K2L | YAGEO | C226551 | 5 |
| Rfbb 10kΩ 1% 0201 | AC0201FR-0710KL | YAGEO | C144833 | 5 |
| Cff 10pF/50V C0G 0201 | GCM0335C1H100FA16D | Murata | C3847895 | 5 |
| Cin 10µF/50V X7S 1210 | GCM32EC71H106KA03L | Murata | C126612 | 5 |
| Cout 22µF/16V X7R 1210 | GCM32ER71C226KE19L | Murata | C126614 | 10 |
| Cvcc 1µF/25V X7R 0603 | GCM188R71E105KA64D | Murata | C85862 | 5 |
| Bypass 100nF/50V X7R 0402 (input and output) | GCM155R71H104KE02D | Murata | C85858 | 10 |
 
**LED Circuits (×11):**
 
| Component | MPN | Manufacturer | LCSC | Qty |
|-----------|------------|--------------|------|-----|
| RGBW LED | QLSP06RGBXWAJ | Quelighting | C17645191 | 11 |
| LED controller | WS2814B | Worldsemi | C22371542 | 11 |
| CCR | BCR421UFDQ-7 | Diodes Incorporated | C2678624 | 44 |
| PFET | CSD25501F3 | Texas Instruments | C2872196 | 44 |
| Rext White 4.02Ω 1% 0402 — **under-rated, replace** | RMCF0402FT4R02 | Stackpole | C2479519 | 11 |
| Rext RGB 13Ω 1% 0402 — marginal | AC0402FR-0713RL | YAGEO | C226780 | 33 |
| 100Ω 1% 0402 | AC0402FR-07100RL | YAGEO | C144808 | 55 |
| 100nF/50V X7R 0402 | GCM155R71H104KE02D | Murata | C85858 | 11 |
| 1µF/25V X7R 0603 | GCM188R71E105KA64D | Murata | C85862 | 11 |
 
**Interface:**
 
| Component | MPN | Manufacturer | LCSC | Qty |
|-----------|------------|--------------|------|-----|
| Board header, 1×04 | BM04B-PASS (JST PA 2.0mm); no MPN or LCSC number in the schematic yet | JST | — | 1 |
| Mating housing and contacts | **TBD** — JST PA series | JST | — | 1 + 4 |
 
---
 
## Part 2 — DemonEye Board
 
### Overview (DemonEye)
 
This module is a compact aluminum-core PCB for automotive DemonEye applications. Board target is 15mm×15mm for the LED/mounting area, open to variation depending on final fit; overall board is closer to 15.5mm×35mm, with the additional ~5mm of length dedicated to the connector. Physical constraint: 16mm×20mm must hold the WS2814F, 4× BCR421, 5× CSD25501F3, 3× LED packages, and a 5- or 6-pin picoBlade header.
 
The module uses a **TLV76701QWDRBRQ1** (TLV767-Q1 family, AEC-Q100) LDO to provide a stable, known regulated rail, and a **single WS2814F** (WS2814B ruled out — package too large for this board) driving **4 independent constant-current color channels (R, G, B, W)**. Each channel is formed by **3 RGBW LED packages wired in series** (same color across all 3 packages), rather than 3 independently-addressable packages — the 3 packages are treated as a single 4-color light source, not 3 separate light sources. Only one WS2814F is needed since a series-wired string can't be independently addressed per package anyway.
 
**Design rationale (series LED packages):** the LDO provides a stable, known voltage to the LED string. Stacking 3 LED packages per channel in series drops the bulk of the excess voltage across the LEDs themselves (distributing heat across 3 packages) rather than having the LDO dissipate it all. The BCR421UFDQ continues to regulate the actual channel current — same shared topology as the DRL board; see [Shared Circuit Building Blocks](#bcr421ufdq--csd25501f3-constant-current-channel-topology).
 
**Addition vs. DRL board:** a master P-FET, configured as a high-side switch (HSS), gates power to the entire LED circuit. Gate is pulled low by default (FET on, LEDs powered); a CLL (headlight) power signal from the OEM driver board pulls the gate high, turning the FET off and cutting power to the LEDs whenever the headlights are on. **See [Merge Notes / Open Questions](#merge-notes--open-questions) — this mechanism needs to be re-examined now that CLL is confirmed to be the shared power-tap net, not a separate always-distinguishable "headlights on" signal.**
 
### Power Architecture (DemonEye)
 
- **Input:** Originally documented as "Same OEM DRL feed as the DRL board," valid automotive $\text{V}_{bat}$ (11.8V–15.6V), clamped by an onboard TVS diode. **This description predates the CLL/DRL pin correction documented in [Vehicle Context](#vehicle-context) and the extended TVS/LDO voltage-margin investigation — DemonEye's actual power tap point and protection scheme have not been finalized to match. See [Merge Notes / Open Questions](#merge-notes--open-questions).**
- **Regulation:** TLV76701QWDRBRQ1 (TLV767-Q1, AEC-Q100 qualified, adjustable) LDO ($\text{V}_{FB} = 0.8\text{V}$).
    - **Target Output ($\text{V}_{out}$):** 12V. At this setpoint, the LDO needs ~0.8–0.9V of headroom above $V_{out}$ to stay in regulation. With $V_{bat}$ 12–16V (engine running), this is comfortably met. With engine off (battery sag toward ~12V or below) and lights on, the LDO will drop into dropout — accepted behavior, results in mild dimming rather than malfunction, and also reduces heat from downstream components under that condition.
    - **Worst-case thermal condition:** max battery voltage (16V) with the LDO in full regulation at 12V — this simultaneously maximizes LDO dissipation (4V drop) and Red-channel BCR421UFDQ dissipation (fixed 12V rail against Red's minimum-Vf-bin string voltage). See [Thermal Management (DemonEye)](#thermal-management-demoneye).
    - **Feedback Divider:** $\text{R}_{top} = \text{R}_{bottom} \cdot (\frac{\text{V}_{out}}{V_{FB}} - 1)$; $R_{top} + R_{bottom} \leq 2.34\text{M}\Omega$ (per $I_{FB} = 50\text{nA}$ constraint), targeting $R_{top}+R_{bottom} \approx 10\%$ of $R_{max}$:
      - $\text{R}_{top} = 221\text{k}\Omega$
      - $\text{R}_{bottom} = 16.2\text{k}\Omega$
    - **Open item — LDO voltage-class mismatch:** TLV76701QWDRBRQ1's absolute maximum VIN is 18V, and the CLL line is now confirmed to be raw, unclamped, load-dump-exposed (see [Vehicle Context](#vehicle-context)). This is the same load-dump-exposure problem worked through at length for this LDO choice — no small-package TVS can safely bridge an 18V-max part to a genuine ~35V suppressed-load-dump event. **This LDO selection needs revisiting** (options discussed: split the 500mA load across two smaller high-voltage LDOs, accept a larger single high-voltage LDO package, or use a compact buck front end like TPSM33620-Q1) — not yet resolved.
- **Master Inhibit / HSS (new vs. DRL):** CSD25501F3 P-FET in series on the rail, $\text{R}_{ds(on)} = 64\text{m}\Omega$. Gate pulled low by default (FET on, LEDs powered); CLL (headlight) power pulls gate high → FET off → LED power cut. This is a single, board-level power gate — separate from the per-channel switch FETs described below. **See [Merge Notes / Open Questions](#merge-notes--open-questions) regarding the CLL-as-both-supply-and-trigger conflict.**
### Constant Current Channel Design (DemonEye)
 
Same core topology as the DRL board (see [Shared Circuit Building Blocks](#bcr421ufdq--csd25501f3-constant-current-channel-topology)), with one structural change: 3 LED packages in series per channel instead of 1 package per set of channels.
 
- **One WS2814F** drives all 4 channels (R, G, B, W) for the module (swapped from WS2814B — package too large for this board's footprint; WS2814F confirmed 8-pin package). Pin names are the same as WS2814B (OUTR/OUTG/OUTB/OUTW/GND/DOUT/DIN/VDD), and VDD range (3.7–5.3V) plus OUTx sink current (16.5mA typ, 15.5–17.5mA range) match WS2814B, so the R5/C1 series-resistor-into-VDD network carries over from DRL unchanged.
- **Data order difference (WS2814F vs. WS2814B) — requires OUTx→LED pin reassignment:** WS2814B latches its 32-bit frame in R,G,B,W byte order; WS2814F latches in **W,R,G,B** order. To keep both boards receiving identical RGBW-ordered packets from the WLED controller (no firmware change), DemonEye's OUTx pins must be cross-wired to the LED color inputs as follows:
  - OUTW → LED **Red** input
  - OUTR → LED **Green** input
  - OUTG → LED **Blue** input
  - OUTB → LED **White** input
  (Each WS2814F output pin ends up driving the color whose data byte actually lands in that pin's latch position, given the WRGB frame order.)
- **Per channel current path:** LDO rail (12V) → LED1 → LED2 → LED3 (same color, 3 packages in series) → BCR421UFDQ OUT pin → Rext → GND. Identical regulation topology to DRL; the difference is 3 series LED voltage drops in the current path instead of 1.
- **Channel current (confirmed):** 125mA, equal across all 4 channels (R, G, B, W) — see [Thermal Management (DemonEye)](#thermal-management-demoneye) for the derivation. Total LDO output current = 4 × 125mA = 500mA, exactly half of the TLV76701QWDRBRQ1's 1A rating.
- **Per-channel switch FET:** CSD25501F3, used identically to DRL — gates the BCR421UFDQ EN pin, driven by WS2814F OUTx through the same RC network / signal-inversion logic as DRL. One CSD25501F3 per channel (4 total), separate from the master Inhibit/HSS FET.
- **LED package:** QLSP06RGBXWAJ (same part as DRL — see [Shared Circuit Building Blocks](#qlsp06rgbxwaj-led-package)), ×3 per board (not ×1 per channel-set — 3 physical packages shared across all 4 channels).
**Open / pending for this section:**
- Per-channel target current is now set at 125mA. **Rext value itself still needs calculation** from the BCR421UFDQ REXT vs. IOUT graph for 125mA — not yet pulled.
- The previously-listed $R_{sense} = 5.6\Omega$ value is **legacy from a different design and should be disregarded.**
- At 125mA and a 12V rail, headroom checks out for typical Vf across the board (BGW: 3×3.2V + 1.4V = 10.6V ≤ 12V; Red: 3×2.2V + 1.4V = 8V ≤ 12V), using the correct $V_{OUT(MIN)}$=1.4V spec per [Shared Circuit Building Blocks](#bcr421ufdq--csd25501f3-constant-current-channel-topology) — full worst-case-bin verification against $V_{OUT(MIN)}$ still pending as a formal check, though the worst-case power numbers are captured in thermal management below.
### Thermal Management (DemonEye)
 
The compact PCB area requires strategic heat distribution to avoid localized hotspots. Distributing voltage drop across 3 series LED packages per channel is the primary thermal strategy vs. concentrating dissipation in the LDO. Board is aluminum-core with a 15×15mm heatsink on the back.
 
**LED Package Thermal Budget (QLSP06RGBXWAJ):**
 
Design point: 125mA per channel, equal across R/G/B/W, evaluated at $T_{amb} = 70°C$.
 
- **Derived thermal resistance** (from datasheet Pd = 3600mW @ Ta=25°C, $T_{J,max}$ = 120°C — see [Shared Circuit Building Blocks](#qlsp06rgbxwaj-led-package)):
$$R_{th(JA)} = \frac{T_{J,max} - T_a}{P_d} = \frac{120-25}{3.6W} = 26.4°C/W$$
- **Available power budget at 70°C ambient:**
$$P_{d(70°C)} = \frac{120-70}{26.4} = 1895mW \text{ per package}$$
- **Actual dissipation at 125mA, typical Vf (Red=2.2V, Blue/Green/White=3.2V, ΣVf=11.8V)** — valid to sum this way *because* all 4 channels share the same current, so $P = I_R V_{f,R} + I_G V_{f,G} + I_B V_{f,B} + I_W V_{f,W}$ factors to $I \times \Sigma V_f$:
$$P = 0.125A \times 11.8V = 1475mW$$
- **Resulting junction temp:** $T_J = 70 + (1.475 \times 26.4) = 108.9°C$ → **11.1°C margin below $T_{J,max}$ (≈22% power margin below the 1895mW budget).**
This applies per physical package — each of the 3 series-connected packages dissipates independently from its own 4 dies; the series connection shares current, not heat, across packages.
 
**BCR421UFDQ Dissipation (per channel, $P = V_{OUT} \times I_{OUT}$, at 12V rail):**
 
- **Green / Blue / White:** $V_{OUT}$ = 1.4V (rail 12V − typ. string 3×3.2V=9.6V, minus the 1.4V regulation node itself lands consistently with datasheet $V_{OUT(MIN)}$ typ) → $P = 1.4V \times 0.125A = 175mW$ each (525mW combined for 3 channels).
- **Red — worst case (16V battery, LDO in full regulation at 12V, Red string at min-Vf bin 3×2.0V=6.0V):**
$$V_{OUT} = 12V - 6.0V = 6.0V \rightarrow P = 6.0V \times 0.125A = 750mW$$
This is the worst-case condition for the Red BCR421UFDQ, since max battery voltage keeps the rail pinned at 12V (LDO in regulation) while minimum Vf leaves the most voltage for the BCR421 to absorb.
- **BCR421UFDQ package rating context:** datasheet gives PD = 1.3W/RθJA=100°C/W (25×25mm 1oz Cu) or PD=1.7W/RθJA=75°C/W (50×50mm 1oz Cu), both on standard FR4 — worse thermal performance than this board's aluminum-core + dedicated 15×15mm heatsink construction. No MCPCB-specific RθJA figure available from the datasheet; real performance on this board is expected to be meaningfully better than the FR4 curves suggest. **Confirmed acceptable per design review; not independently quantified via dielectric/heatsink Rth calc or prototype measurement.**
**LDO (TLV76701QWDRBRQ1) Dissipation:**
 
- **Total LDO output current:** 4 channels × 125mA = 500mA (exactly half of TLV76701QWDRBRQ1's 1A rating).
- **Worst case (16V battery, 12V rail):** $V_{drop}$ = 4V → $P = 4V \times 0.5A = 2.0W$
- **Best case (engine running, ~12–13V battery):** $V_{drop}$ ≈ 0.8–1V → $P ≈ 0.4$–$0.5W$
- Engine-off dropout condition reduces LDO dissipation further (output sags with input, drop voltage shrinks) at the cost of some LED dimming — self-limiting in the direction that helps thermal margin.
**Summary — Worst-Case Total Heat (16V battery, 12V rail, min-Vf Red bin):**
 
| Source | Power |
|---|---|
| LED packages (3× combined, typical Vf) | ~4.4W (3 × 1475mW) |
| BCR421UFDQ (G+B+W, typ) | 525mW |
| BCR421UFDQ (Red, worst case) | 750mW |
| LDO (worst case) | 2.0W |
| **Total** | **~7.7W** |
 
Note: LED package figures use typical Vf (per-package self-heating, independent of rail/battery voltage) while BCR421/LDO figures use worst-case battery/Vf conditions — these are somewhat mismatched conditions layered for a conservative combined estimate, not a single fully self-consistent worst-case corner. Board-level thermal (shared heatsink loading from all sources simultaneously) not yet analyzed.
 
### Component Summary / BOM (DemonEye)
 
| Component | Role | Key Spec | Datasheet | Qty (per board) |
| :--- | :--- | :--- | :--- | :--- |
| **TLV76701QWDRBRQ1** | LDO Regulator (TLV767-Q1 family, AEC-Q100, adjustable) — **selection under review, see Power Architecture open item** | $\text{V}_{FB} = 0.8\text{V}$; 8-pin 3×3mm VSON (DRB); 2.5–16V in (18V abs max); target $V_{out}$=12V, $I_{out}$≈500mA (4×125mA); JLCPCB C2861199 | https://www.ti.com/lit/ds/symlink/tlv767-q1.pdf | 1 |
| **CSD25501F3** | Master Inhibit / HSS FET (rail disable via CLL signal — see Merge Notes) | $\text{R}_{DS(on)} = 64\text{m}\Omega$; $\text{V}_{GS(th)} = 0.75\text{V}$ | https://www.ti.com/lit/ds/symlink/csd25501f3.pdf | 1 |
| **CSD25501F3** | Per-channel switch FET (gates BCR421UFDQ EN, same use as DRL) | $\text{R}_{DS(on)} = 64\text{m}\Omega$; $\text{V}_{GS(th)} = 0.75\text{V}$ | https://www.ti.com/lit/ds/symlink/csd25501f3.pdf | 4 |
| **BCR421UFDQ** | Constant-current regulator, per channel | $R_{INT}$ = 95Ω typ; $V_{OUT(MIN)}$ = 1.4V typ ($I_{OUT}$>18mA) | (project file) BCR420UFDQBCR421UFDQ.pdf | 4 |
| **QLSP06RGBXWAJ** | RGBW LED package, ×3 in series per channel | same part as DRL board — see [Shared Circuit Building Blocks](#qlsp06rgbxwaj-led-package) | (project file) qlsp06rgbxwaj274_v1_0.pdf | 3 |
| **WS2814F** | LED controller, drives all 4 channels | 8-pin; VDD 3.7–5.3V; OUTx sink 16.5mA typ; data frame order **WRGB** (vs. WS2814B's RGBW) — requires OUTx→LED pin reassignment, see above | (project file) WS2814F.pdf | 1 |
| $\text{R}_{ext}$ | Current Sense (per channel) | Target 125mA/channel — **value TBD**, needs REXT vs. IOUT graph lookup (was 5.6Ω, flagged legacy/disregard) | | 4 |
| TVS / Rectifier | **Not yet selected** | Needs to survive genuine ISO 16750-2 load-dump exposure per corrected Vehicle Context understanding, within the 16mm×20mm board footprint constraint alongside all other components | — | — |
 
---
 
## WLED / Control Architecture (Shared)
 
- **Controller:** ESP32-S3 running WLED — separate board, independently powered, sends WS281x data to both the DRL board and DemonEye board
- **Protocol:** WS281x single-wire to WS2814B (DRL) / WS2814F (DemonEye) chain
- **DRL mode:** White channel full brightness + optional RGB trim
- **Turn signal:** RGB amber (Red+Green) sequential animation — supplementary to OEM turn signal and fender side markers; no regulatory brightness requirement
- **DRL board on/off:** Board powered from CLL relay. Confirmed by observation that CLL remains active with headlights off, consistent with correct DRL behavior (board should be powered whenever DRL is meant to operate, independent of headlight state). WLED sends data regardless; board simply doesn't respond when unpowered.
- **DemonEye board on/off:** Intended to be powered by default and cut by a CLL-derived "headlights on" signal — **see [Merge Notes / Open Questions](#merge-notes--open-questions)**, since CLL is now understood to be the same net used as the DRL board's primary power supply, not a separately-distinguishable headlight-specific signal.
- **PWM frequency:** WS2814x OUTx at 2kHz — above flicker threshold, within BCR421 25kHz EN pin limit
- **Flicker:** Not a concern on DRL — 2.2MHz buck (lower at light load) + 2kHz WS2814B PWM + BCR421 linear regulation = triple isolation from input ripple to LED current. DemonEye's equivalent isolation chain (LDO or buck front end, still TBD) not yet analyzed.
---
 
## Open Items / Pending (Both Boards)
 
| Item | Board | Status | Notes |
|------|-------|--------|-------|
| Rext power rating | DRL | **Must fix before ordering** | White 4.02Ω 0402 dissipates 113-225mW against a 62.5mW rating; the 13Ω parts are marginal. See [Thermal Budget (DRL)](#thermal-budget-drl) |
| Brightness limit | DRL | **Must settle before use** | About 25% white-only or 11% all-channel at 70°C by estimate. Set the WLED limit so that it survives a reset; consider a temperature sensor on the board |
| Prototype thermal validation | DRL | **Post-build** | Start at low brightness. Measure board, LED and converter temperature in the closed headlamp, and the real enclosure temperature |
| LED current | DRL | **Post-build** | Measure white and colour channel current; expected about 175mA and 70mA |
| LED part variant | Both | **Pending** | The "-274" datasheet (300mA, 3600mW) and the one LCSC lists for C17645191 (no suffix, 400mA, 5000mW) may be different variants. This document uses the lower "-274" ratings, which are safe for either |
| Connector parts | DRL | **Pending** | Header has no MPN or LCSC number in the schematic; choose the mating housing, contacts and wire size, and check the 3A rating |
| Confirm CLL vs. DRL activation behavior | DRL | **Resolved** | Confirmed by observation: board and LEDs remained powered with headlights off, meaning CLL is active independent of headlight beam state — consistent with correct DRL function. |
| Confirm DRL pin's actual downstream function | DRL | **Pending** | Working theory: DRL pin drives a transistor gate/base selecting between a low-current default state (~11.6mA measured) and full brightness (~250mA measured) on the MAX16833C's current reference — not confirmed by tracing the actual circuit (runs under a metal shield). Not required for the corrected power-tap plan, but worth resolving for full documentation accuracy. |
| Confirm OEM current measurements against possible internal PWM dimming | DRL | **Pending** | ~11.6mA and ~250mA readings were taken on a DC multimeter (average-reading). If the MAX16833C PWM-dims the LED string internally, these won't distinguish that from genuine continuous current — recommend scope verification across the shunt if precision matters for future comparisons. |
| DemonEye power tap / CLL conflict | DemonEye | **Pending — see Merge Notes** | DemonEye's design assumes CLL is available as a separate "headlights on" trigger distinct from its own power supply; this may no longer be architecturally consistent now that CLL is confirmed as the shared board power tap. |
| DemonEye TVS/rectifier/LDO selection | DemonEye | **Pending** | Extended search did not converge on a small-package (16mm×20mm board budget) solution that both survives genuine load-dump exposure and fits the current LDO's 18V abs max — see Power Architecture open item. Options on the table: split load across two smaller high-voltage LDOs, larger single high-voltage LDO, or compact buck front end (e.g., TPSM33620-Q1). |
| DemonEye Rext value | DemonEye | **Pending** | Target 125mA/channel; needs REXT vs. IOUT graph lookup from BCR421UFDQ datasheet |
| DemonEye PCB layout | DemonEye | **Pending** | Fit WS2814F, 4× BCR421, 5× CSD25501F3, 3× LED packages, TVS/rectifier (TBD part), LDO/buck (TBD part), and 5/6-pin picoBlade header within 16mm×20mm |
 
---
 
## Merge Notes / Open Questions
 
Two things surfaced while combining these documents that weren't fully resolved in either source document individually — flagging both explicitly rather than silently picking an answer:
 
1. **DemonEye's power tap vs. its "CLL trigger" mechanism may now be in direct conflict.** DemonEye's design (written before the CLL/DRL pin correction) describes two things that were previously assumed independent: (a) DemonEye's own Vbat input, originally described as "same OEM DRL feed as the DRL board," and (b) a separate "CLL (headlight) power signal" used purely as a logic-level trigger to gate the master inhibit FET off when headlights are on. Given this session's finding that **DRL is not a power-carrying net at all**, and **CLL is the actual shared power supply**, DemonEye's own power tap almost certainly also needs to move to CLL — the same correction just made for the DRL board. But if DemonEye's own supply *is* CLL, it can no longer also treat CLL as a distinguishable "headlights are on, turn yourself off" signal, since by definition CLL would always be present whenever the board itself has power. This needs a real design decision: either DemonEye needs a genuinely different signal to detect "headlights on" (if such a signal exists on this connector or elsewhere), or the master-inhibit-on-headlights concept needs to be rethought entirely for DemonEye specifically.
2. **BCR421UFDQ's two voltage specs ($V_{DROP}$ vs. $V_{OUT(MIN)}$) are correctly used for two different purposes in the current documents, contrary to an earlier working assumption in this project that they were being conflated.** The REXT-setting formula correctly uses $V_{DROP}$ = 0.95V typ; headroom/margin checks correctly use $V_{OUT(MIN)}$ = 1.4V typ. Flagging this so it doesn't get "fixed" incorrectly in a future pass — worth a final check that every instance in this document uses the right one for its purpose, but no error was found in this merge.
---
 
## Reference Documents
 
| Document | Location |
|----------|----------|
| BCR421UFDQ datasheet (DS39535 Rev 4-2) | Project |
| QLSP06RGBXWAJ-274 datasheet (V1.0) | https://www.quelighting.com/proimage/control_page/qlsp06rgbxwaj-274_v1.0.pdf |
| CSD25501F3 datasheet (SLPS692C) | Project |
| TPSM33620-Q1 datasheet (SNVSCS7E) | https://www.ti.com/lit/ds/symlink/tpsm33620-q1.pdf |
| BCR420UFD/BCR421UFD datasheet (DS38588), source of the Rext curve | https://www.diodes.com/assets/Datasheets/BCR420UFD-BCR421UFD.pdf |
| QLSP06RGBXWAJ datasheet (V1.0, no suffix) | LCSC C17645191 |
| WS2814B datasheet (V1.4) | Project |
| WS2814F datasheet | Project |
| TLV767-Q1 datasheet | https://www.ti.com/lit/ds/symlink/tlv767-q1.pdf |
| CSD25501F3 datasheet | https://www.ti.com/lit/ds/symlink/csd25501f3.pdf |
| Samsung MLCC catalog (MLCC_2512.pdf) | Project |
| Vishay T15B22A datasheet (98360) | Project |
| S4PM/S4PJ datasheet | Project |
| SZESD7241 datasheet | Project |
| D15V0H1U2LP datasheet (DemonEye TVS candidate, evaluated and not yet finalized) | Project |
| MAX16833C datasheet | https://www.analog.com/media/en/technical-documentation/data-sheets/MAX16833-MAX16833G.pdf |
