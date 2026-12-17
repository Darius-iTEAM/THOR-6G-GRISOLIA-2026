# 01 — System Architecture (`THOR-6G-GRISOLIA-2026`)

This folder contains the high-level and detailed schematic diagrams (Visio `.vsdx` and `.png`) for the **THOR** testbed[cite: 4].

![THOR Architecture](THOR%20Architecture.png)

## Configurations

### 01. Conducted Measurement
* **Signal flow:** Optical generation → waveguide filtering → spectrum analysis.
* **Stage breakdown:** Tunable Laser 3 + VSG-modulated DML → Optical Coupler (FC/APC - FC/PC single-mode fiber) → Optical Attenuator → High-speed Photodetector (1 mm coaxial output) → WR-10 Adapter → High-pass Filter → Broadband Detector (`DW-2`) → Rohde & Schwarz Spectrum Analyzer[cite: 3, 4].

### 02. Free-Space Wireless Measurement
* **Signal flow:** Optical generation → F-band wireless link (94–140 GHz) → spectrum analysis.
* **Stage breakdown:** Identical optical generation and photodetection up to the WR-10 High-pass Filter, followed by W-band Amplifier → W-F Rectangular Adapter (WR-10 to WR-8) → TX Horn Antenna → Free-Space Link (94–140 GHz) → RX Horn Antenna → F-W Rectangular Adapter → W-band Amplifier → W Waveguide → Envelope Detector (ED) → Rohde & Schwarz Spectrum Analyzer[cite: 3].

## Included Diagrams
* `THOR Architecture.jpg` — Master overview diagram[cite: 3].
* `Architecture 1–3.vsdx / .png`, `Test Architecture.vsdx / .png`, `Nuevo Esquema.vsdx / .png` — Iterative Visio schematics[cite: 4].
