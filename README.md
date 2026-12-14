# DIY Low-Wind Horizontal-Axis Wind Turbine (HAWT) & 50 Hz Inverter System

A hands-on renewable energy and power electronics build featuring a **low-wind Horizontal-Axis Wind Turbine (HAWT)** converted from a ceiling fan into a permanent magnet generator, paired with a **12 V battery charging/protection stage** and a **50 Hz AC inverter** using a CD4047 oscillator and IRFZ44N MOSFETs.

---

## System Overview
1. **Permanent Magnet Generator (PMG):** Built by adapting a ceiling fan with neodymium magnets and rewound with **1 mm copper wire**, engineered to generate useful output (~40–50 W) under low-wind conditions.
2. **Charging & Protection Stage:** Regulates generator output to charge a **12 V battery** safely with auto-cutoff protection.
3. **50 Hz Inverter Stage:** Uses a **CD4047** astable/flip-flop stage driving **IRFZ44N** power MOSFETs into a **12-0-12 transformer** to step up to 50 Hz AC.

---

## Hardware & Key Components
* **Generator & Rotor:** Modified ceiling fan stator/rotor, neodymium magnets, 1 mm enamelled copper winding wire, HAWT blade assembly
* **Energy Storage & Protection:** 12 V battery, charge regulation & auto-cutoff protection circuitry
* **Inverter Stage:** CD4047 IC, IRFZ44N N-channel MOSFETs, 12-0-12 center-tapped transformer (50 Hz target)
* **Design & Simulation Tools:** KiCad / LTSpice (where applicable), multimeter / oscilloscope bench testing

---

## Block Flow
```text
[Low-Wind HAWT Blades] ──> [Ceiling Fan PMG (Neodymium + 1mm Cu)] ──> [Rectification & Auto-Cutoff] ──> [12V Battery] ──> [CD4047 + IRFZ44N + 12-0-12 Transformer] ──> [50 Hz Output]
