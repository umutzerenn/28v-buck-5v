# 28v-buck-5v — 28 V → 5 V / 2 A Synchronous Buck Module

A compact 5 V / 2 A point-of-load supply for **28 V vehicle and aircraft DC buses**, designed around the ADI **LT8641** (65 V, 3.5 A Silent Switcher). The design covers the MIL-STD-704 normal operating envelope (18–50 V) on its own; reverse polarity, surge and spike protection are left to a dedicated front-end card (Card 3 of the series).

> **Status:** Design complete — simulated in LTspice, schematic ERC-clean, 4-layer PCB DRC-clean, Gerbers verified in the JLCPCB viewer. **Not yet fabricated.**

| Top | Bottom |
|---|---|
| ![Top](docs/img/3d_front.png) | ![Bottom](docs/img/3d_back.png) |

---

## Specifications

| Parameter | Value | Verified by |
|---|---|---|
| Input voltage, full performance | 18 … 32 V | LTspice A2 |
| Input transient | 50 V / 50 ms, survives **and stays in regulation** (IC VIN max 65 V) | A2, A4 |
| UVLO | on ≈ 16.5 V, off ≈ 15 V (1.5 V hysteresis) | A5 |
| Output voltage | 5.0 V, ±4 % total static tolerance (line + load + temperature + resistor tolerance) | Worst-case analysis: 4.82 … 5.19 V |
| Output current | 0 … 2 A continuous | A1 |
| Output ripple | ≤ 30 mVpp (sim: 2.4 mVpp) | A1, A2 |
| Load step 0.2 ↔ 2 A @ 1 A/µs | ≤ ±250 mV (sim: −158 / +146 mV, recovery < 200 µs) | A3 |
| Efficiency @ 28 V, 2 A | ≥ 88 % (sim: ~95 % with real inductor losses) | A1 |
| Switching frequency | 400 kHz, spread spectrum (+22 %, 2.5 kHz triangle) | datasheet |
| Protection / interface | soft-start (~4 ms), open-drain **PG**, short-circuit safe (current limited) | A5, A6 |
| Ambient temperature | −40 … +85 °C | thermal calculation |
| Board | 35 × 26 mm, 4 layers, 1.6 mm, 2 × M3 (isolated) | — |

## Connectors (Molex Micro-Fit 3.0, right angle, latching)

| Connector | Pin 1 (square pad) | Pin 2 | Pin 3 |
|---|---|---|---|
| **J1** — input | VIN | GND | — |
| **J2** — output | VOUT | GND | PG |

Pin rule used across the series: **pin 1 = power, GND in the middle, signals last.** Pin labels are printed next to each pin on the bottom side.

**PG is open-drain.** Add a pull-up to the host's logic rail (1.8–5 V) on the receiving side: **10 kΩ recommended (range 4.7 kΩ – 100 kΩ).** The on-board pull-up R7 (100 kΩ to VOUT) is DNP and only intended for stand-alone testing.

---

## Design Highlights

**IC selection.** LT8641 was chosen over TI LMR38020: 3.5 A rating leaves 75 % current margin at 2 A (LMR38020: 0 %), and a built-in LTspice model made full simulation possible. H-grade part (Tj −40 … 150 °C) because the short-circuit case reaches ~130 °C at 85 °C ambient.

**Frequency.** 400 kHz keeps the switching frequency below the AM band and keeps on-time at 50 V input five times above the minimum on-time. The 2 MHz capability of the part is not usable with a 50 V transient requirement.

**Silent Switcher layout.** VIN and GND are split into two mirror-image hot loops (C1 on VIN1/GND1, C2 on VIN2/GND2). The loops carry opposite currents and their magnetic fields cancel. Loop area is ~1.5–2 mm² with an unbroken GND plane 0.1 mm below (In1). Pins 5 and 12 are missing in the package; that space is used to widen the hot-loop copper.

**Switch node.** Kept "as wide as the current needs, as small in area as possible": center pads → narrow column under the package → inductor. No vias on SW.

**Feedback.** The divider is placed directly above the FB pin with no vias. VOUT is sensed with a dedicated **Kelvin trace** from the output capacitor pad through a quiet area of the board, so the 2 A path drop does not enter the regulation loop.

**Stack-up.**

| Layer | Use |
|---|---|
| L1 (F.Cu) | components, hot-loop / SW / VOUT copper, signals, GND pour |
| L2 (In1) | **solid GND, never split** |
| L3 (In2) | VIN island + VOUT island + GND |
| L4 (B.Cu) | GND + a few slow signals |

GND stitching vias every ~3 mm around the board edge.

**Mechanical.** Two M3 holes on a diagonal (not on one edge, which would leave the connector side free to flex). Holes are non-plated and isolated: bonding the board GND to the chassis is a system-level decision.

---

## Simulation Results (LTspice)

| Run | Scenario | Key result |
|---|---|---|
| A1 | 28 V, 2 A steady state | VOUT 5.023 V, ripple 2.4 mVpp |
| A2 | VIN sweep 18 / 28 / 32 / 50 V | line regulation 0.5 mV over the whole range |
| A3 | Load step 0.2 ↔ 2 A, 1 A/µs | −158 / +146 mV, no ringing (realistic L and C models) |
| A4 | Line step 28 ↔ 50 V, 2.2 V/µs | ±8 mV |
| A5 | UVLO and soft-start | on 16.5 V, off 14.8 V, 10–90 % rise 3.2 ms; PG drops before VOUT |
| A6 | Hard short at 2 A | peak inductor current 5.5 A (below saturation), sustained 4.3 A, no runaway |

| | |
|---|---|
| ![A1](docs/img/A1_steady_state.png) | ![A3](docs/img/A3_load_step.png) |
| ![A5](docs/img/A5_uvlo_startup.png) | ![A6](docs/img/A6_short.png) |

## Thermal

Worst case 32 V, 2 A, 85 °C ambient: IC dissipation ≈ 0.48 W → Tj ≈ 104–109 °C (θJA 40–50 °C/W), 41–46 °C below the H-grade limit. Inductor ≈ 91 °C (rated 165 °C). Under a sustained short, Tj ≈ 127–130 °C.

---

## Known Limitations

- **Not fabricated.** All results come from simulation, hand calculation, ERC and DRC.
- Output capacitors are industrial-grade X7R (not AEC-Q200). For series production, evaluate automotive or military-grade equivalents.
- The top of the spread-spectrum sweep (488 kHz) can approach the AM band edge (~530 kHz) with oscillator tolerance. For production, consider ~380 kHz nominal.
- θJA is an estimate based on a 4-layer board with large copper areas. It is not measured.
- Board is 35 × 26 mm, 1 mm over the 25 mm target, to fit two M3 holes.
- No input EMI filter or surge protection on this card; they belong to the front-end card. Conformal coating is recommended for harsh environments.

## Fabrication Notes

4-layer, 1.6 mm, thin L1–L2 prepreg (~0.1 mm), **1 oz on all layers** (including inner layers, for heat spreading), tented vias. Gerbers and drill files: `hardware/28v-buck-5v/gerber/` (zipped in `production/`). Approximate prototype cost: about $8 for 5 bare boards at JLCPCB, plus shipping.

## Repository Structure

```
├── README.md
├── docs/
│   ├── GT-001_*.md          design notes: IC selection, hand calculations, simulation + thermal (Turkish)
│   ├── GT-002_*             schematic design note, ERC report, schematic PDF
│   ├── GT-003_*             PCB design note, DRC report
│   ├── img/                 simulation plots, 3D renders
│   └── sim/                 LTspice files (A1–A6)
└── hardware/28v-buck-5v/
    ├── *.kicad_pro / _sch / _pcb
    ├── 28v-buck-5v.kicad_sym, 28v-buck-5v.pretty/   project symbol and footprint libraries
    ├── 3d/                  STEP models (LT8641, Molex)
    ├── gerber/              Gerber + Excellon drill files
    └── production/          zipped fabrication package
```

## Tools

KiCad 10 · LTspice · Coilcraft MAG Pro (inductor losses)

---

Part of a hardware design portfolio series. Previous card: [usbc-3v3-psu](https://github.com/umutzerenn/usbc-3v3-psu).
