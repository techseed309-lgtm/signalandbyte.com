---
title: Engines Made of Sound: Power With Zero Moving Parts
description: How thermoacoustic engines turn heat into roaring sound waves generating up to 102 kW — or pump heat to 80 °C with zero chemical refrigerants — plus our free Python sizing tool.
date: 2026-11-23
tags: Science, Energy, Engineering, Build
image: /og.png
---

A sealed metal pipe with zero pistons, zero crankshafts, zero valves, and zero lubricating oil in its hot zone can turn raw heat into a roaring sound wave that generates **102 kilowatts of electricity** — or run backward to heat and cool buildings with **zero chemical refrigerants**.

## How a sound wave becomes a heat engine

Every sound wave is a coupled cycle of motion and temperature. As gas parcels shuttle back and forth, compression raises their temperature and expansion lowers it. Place a porous plug of woven **stainless-steel wire mesh** across a sharp temperature gradient, and every oscillation transfers heat from the hot face into the compressed gas, amplifying the acoustic wave on every cycle.

The single physical dimension that decides whether a tube sings or stalls is the **thermal penetration depth ($\delta_\kappa = \sqrt{2\alpha/\omega}$)** — the distance heat diffuses into the gas during one wave cycle.

## Standing-wave stacks vs the Los Alamos Stirling loop

Straight standing-wave pipes rely on imperfect thermal contact ($r_h \approx 1\text{–}2\,\delta_\kappa$) to create a phase delay, which typically caps efficiency near ~10%. In *Nature* (1999), Scott Backhaus and Greg Swift at **Los Alamos National Laboratory** looped the acoustic path into a closed torus so pressure and gas velocity move in phase like a Stirling cycle — packing the regenerator with fine mesh ($r_h \ll \delta_\kappa$) and achieving **30% thermal-to-acoustic efficiency (41% of Carnot)** and 710 W with no moving parts.

## From a 2.6 W workbench tube to 102 kW and 80 °C heat pumps

Acoustic power scales with mean gas pressure times sound speed. Swapping 1-bar atmospheric air (`343 m/s`) for pressurized helium (`~1,008 m/s`, ~6× higher thermal conductivity) multiplies output by orders of magnitude:

| System | Working Gas & Pressure | Mesh / Mode | Verified Output & Efficiency |
|---|---|---|---|
| **Workbench Starter (`sound-engine-lab`)** | 1 bar Air (`85 Hz`) | `#12` screen · standing-wave | `2.6 W` electric via reversed 8-Ω subwoofer |
| **Los Alamos Prototype (1999)** | 30 bar Helium (`80 Hz`) | `#80` mesh · traveling-wave torus | `710 W` acoustic · `30%` (`41%` of Carnot) |
| **CAS TIPC Generator** | 150 bar (`15 MPa`) Helium (`530 °C`) | `#200` mesh · dual-core Stirling | `102 kW` electric · `~28%` (modeled `34%` at `600 °C`) |
| **BlueHeart Energy / TNO Heat Pump** | 60 bar Helium (`60 Hz`) | Reversible acoustic heat pump | `6 kW` thermal · `-20 °C` to `80 °C` · `0 HFCs` |

## The three real engineering bottlenecks

1. **Flexure-bearing linear alternator cost:** Precision permanent-magnet alternators moving across paper-thin air gaps remain the dominant commercial cost driver.
2. **Hermetic helium containment:** Keeping small helium atoms sealed at 60–150 bar for 20 years demands fully welded pressure vessels with zero dynamic shaft seals.
3. **Heat-exchanger drag:** Transferring kilowatts across a gas column oscillating only centimeters peak-to-peak without viscous acoustic damping requires tight fin geometry.

## Try the open-source sizing calculator

Clone our zero-dependency Python calculator (`thermoacoustic_calc.py` + unit tests) to size your own resonator length, thermal penetration depth, standard stainless-steel mesh number, buffer tube, and load resistor: `files/episodes/2026-11-23-sound-engine/repo/`.

## Sources

- Backhaus, S., & Swift, G. W. (1999). *A thermoacoustic Stirling heat engine.* Nature, 399(6734), 335–338.
- Swift, G. W. *Thermoacoustics: A Unifying Perspective for Some Engines and Refrigerators.* Acoustical Society of America / Springer.
- Technical Institute of Physics and Chemistry (TIPC), Chinese Academy of Sciences (CAS): 102 kW thermoacoustic Stirling generator.
- BlueHeart Energy & TNO (Netherlands): 6 kW refrigerant-free thermoacoustic heat pump core (Copeland & EIC Fund April 2025; EU Just Transition Fund IJmond pilot line May 2026).
