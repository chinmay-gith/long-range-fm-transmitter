

https://github.com/user-attachments/assets/ac312b4b-6ffe-4ef5-baa9-aebe06a1944c



# 📡 Long-Range FM Transmitter — 3-Stage Discrete RF Design

A discrete, all-transistor VHF FM transmitter built from the ground up — audio preamp, Colpitts LC oscillator/modulator, and a Class-C RF power amplifier feeding a matched Yagi antenna. Designed, hand-built, tuned, and field-range tested.

![Language](https://img.shields.io/badge/domain-RF%2FAnalog-blue)
![Stages](https://img.shields.io/badge/topology-3--stage%20discrete-orange)
![Sim](https://img.shields.io/badge/simulated-LTspice-green)
![Status](https://img.shields.io/badge/status-field--tested-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Why this project

Most hobbyist FM transmitter builds are single-transistor oscillators with no isolation and heavy frequency drift the moment you touch the antenna or move your hand near the coil. This design instead uses a **3-stage buffered topology** — preamp → oscillator → power amp — specifically to decouple the antenna's variable loading from the oscillator tank, which is the single biggest source of drift in low-cost FM transmitter circuits. That design choice, and validating it against real field behavior, is the actual engineering content of this project.

## System Block Diagram

```
                 ┌──────────────┐     ┌────────────────────┐     ┌──────────────────┐
   Electret  ──▶ │  Q1 Audio    │ ──▶ │  Q2 Colpitts RF     │ ──▶ │  Q3 Class-C RF    │ ──▶ Yagi
   Mic            │  Preamp      │     │  Oscillator/Mod.    │     │  Power Amplifier  │      Antenna
                 └──────────────┘     └────────────────────┘     └──────────────────┘
                    R1-R5, C1-C3         L2, TR1 (tank),            L3/L4, TR2
                                          C5 (modulation coupling)   (matching network)
```

## Circuit Stages

| Stage | Transistor | Function | Key components |
|---|---|---|---|
| Audio Preamp | Q1 (2N3904) | Boosts electret mic signal to modulation level | R1–R5, C1–C3 |
| RF Oscillator / Modulator | Q2 (2N3904) | Colpitts LC tank generates and frequency-modulates the VHF carrier | L2, TR1 (30–50 pF trimmer tank), C5/C6 |
| RF Power Amplifier | Q3 (2N3904) | Class-C amplification, drives antenna matching network | L3, L4, TR2, C9–C11 |
| Output Matching | — | Impedance-matches PA output to 50Ω Yagi feed, tuned via TR2 | L4, TR2, Yagi antenna |

**Why isolation matters:** without a buffered PA stage, any change in antenna impedance (wind moving the antenna, hand capacitance, orientation) reflects straight back into the oscillator tank and pulls the carrier frequency. Splitting oscillation (Q2) from radiation (Q3) keeps the tank's loaded Q stable regardless of what the antenna sees.

## Schematic

Full hand-annotated schematic with measured/selected component values:

![Circuit schematic](schematic.jpg)

## Built Board

Assembled on a VK556 kit layout, hand-wound air-core coils (5-turn), ceramic trimmer capacitors for frequency and matching adjustment:

![Assembled board](board.jpeg)

## LTspice Simulation

Simulated prior to build to validate the oscillation startup condition and PA output swing:

- **Supply:** VCC = 9V
- **Q1, Q2, Q3:** 2N3904
- **Tank:** L2 = 100nH, TR1 = 30pF (Colpitts feedback ratio set via C5/C6 split)
- **Output:** matched into 50Ω antenna load through L4/TR2

*(`.cir` netlist not yet included in this repo — see Roadmap below.)*

## Build & Tuning Specs

- Frequency tuning via ceramic air trimmers (5–30 pF, TR1 & TR2) and hand-wound 5-turn copper air-core coils.
- Tuning procedure:
  1. **Indoor bench tuning** — adjust TR1 while monitoring a portable FM radio for a clean, stable capture at the target frequency.
  2. **Antenna matching** — adjust TR2/L4 for maximum radiated signal strength without detuning the oscillator (this is the isolation payoff — PA-side adjustments don't pull the carrier).
  3. **Field range test** — walk the receiver outward from the transmitter to confirm range and audio fidelity hold up outside the lab bench.

## Results

- Clean, low-drift FM audio confirmed on a standard consumer FM receiver.
- Signal held up over an extended outdoor range test — see demo videos below.

| Video | What it shows |
|---|---|
| `media/output.mp4` | Bench build / signal output |
| `media/video1.mp4` | Tuning process |
| `media/range.mp4` | Outdoor range test |
| `media/finaldemo.mp4` | Full final demo |

## Roadmap

- [ ] Add LTspice `.asc`/`.cir` source file
- [ ] Add PCB layout (currently perfboard/kit build)
- [ ] Frequency stability vs. temperature characterization
- [ ] Swap Yagi for a tuned dipole and compare range

## Repo Contents

```
.
├── README.md
├── LICENSE
├── schematic.jpg      — full annotated circuit schematic
├── board.jpeg          — assembled board
└── media/
    ├── output.mp4
    ├── video1.mp4
    ├── range.mp4
    └── finaldemo.mp4
```

---

**Author:** Chinmay — Electronics & Communication Engineering, building toward RF/analog and semiconductor-adjacent roles.
