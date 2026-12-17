# 02 — DML Phase Noise Diagnosis & Thorlabs PRO8000 Solution

## 1. Problem Description (~205 kHz Phase Noise Spur)
When operating the **Xeston 9015E** DMLs with their integrated **XGT8011-001D** driver, heterodyne beating against a narrow-linewidth tunable laser revealed a prominent periodic component around **205.1 kHz** with multiple harmonics (broadening the beat spectrum to ~800 MHz – 2.5 GHz). Two root causes from the original driver were investigated:
1. **TEC PWM Switching:** Feedback-loop switching around **200–205 kHz** for temperature/wavelength stabilization.
2. **APC (*Automatic Power Control*) Mode:** Constant-power feedback acting on the laser bias current, capable of inducing unwanted frequency/chirp modulation[cite: 5].

## 2. Proposed Solution: Driver Decoupling & Thorlabs PRO8000 (ITC8052)
To preserve the direct RF modulation port while eliminating the ~205 kHz spur, the **Xeston 9015E** module is physically desoldered from the **XGT8011-001D** PCB and driven by the **Thorlabs PRO8000** mainframe (Slot 3: **ITC8052** combined LD/TEC module) in **ACC (*Automatic Current Control*)** mode with linear temperature control[cite: 5].

<p align="center">
  <img src="Diagrams/DML%20-%20ThorLab%20pro8000%20conection%20v3.png" alt="DML to Thorlabs PRO8000 Connection Diagram v3" width="750"/>
</p>

<details>
<summary><b>Click to expand: Pinout Mapping (Xeston 9015E ↔ Thorlabs ITC8052)</b></summary>

#### Xeston 9015E (7-Pin Butterfly, Anode Ground)
| Xeston 9015E Pin | Internal Function | Thorlabs ITC8052 Connector | Safety & Wiring Notes |
| :--- | :--- | :--- | :--- |
| **Pin 1 & 2** | Thermistor (10 kΩ @ 25 °C) | **DB-15** Pins 5 & 6 (Sensor +/-) | Shielded twisted pair; ground shield at PRO8000 side only. |
| **Pin 3** | **DC Laser Bias (-)** | **DB-9** Pins 3 & 4 (LD Cathode -) | Max reverse voltage $V_{rl} \le 2.0\text{ V}$; max current $100\text{ mA}$. |
| **Pin 4 & 5** | Monitor Photodiode (MPD) | **NC (Disconnected)** | Leave open and insulated with heat-shrink tubing (ACC mode). |
| **Pin 6** | **TEC (+)** | **DB-15** Pins 1 & 2 (TEC +) | Thick twisted pair (AWG 18–20); $I_{\text{TEC, max}} = 1.7\text{ A}$. |
| **Pin 7** | **TEC (-)** | **DB-15** Pins 3 & 4 (TEC -) | Thick twisted pair (AWG 18–20). |
| **Case** | **LD Anode (+) / RF Ground** | **DB-9** Pins 1 & 2 (LD Anode +) | **Electrically isolate** from optical table[cite: 5]. |

</details>

<details>
<summary><b>Click to expand: Target Operating Parameters (100 GHz Beat)</b></summary>

| Parameter | DML 1 (ITU Ch. 37 — 1547 nm) | DML 2 (ITU Ch. 36 — 1548 nm) |
| :--- | :--- | :--- |
| **Part Number / S/N** | `9015E-W37-P10-C1` / `5D3394` | `9015E-W36-P10-C1` / `5D2954` |
| **Wavelength** | 1547.72 nm (193.7 THz) | 1548.51 nm (193.6 THz) |
| **Chip Temperature ($T_{\text{chip}}$)** | **24.3 °C** | **21.7 °C** |
| **Operating Current ($I_{\text{op}}$)** | **66.2 mA** ($I_{\text{th}} = 9.8\text{ mA}$) | **63.2 mA** ($I_{\text{th}} = 7.4\text{ mA}$) |
| **Hardware Current Limit ($I_{\text{LIM}}$)** | 85–90 mA (Abs. max 100 mA) | 85–90 mA (Abs. max 100 mA) |
| **TEC Current Limit ($I_{\text{TEC, LIM}}$)** | 1.4–1.5 A (Abs. max 1.7 A) | 1.4–1.5 A (Abs. max 1.7 A)[cite: 5] |

</details>

## 3. Critical Engineering & ESD Safeguards
* **Galvanic Isolation (Ground Loop Prevention):** Because the Xeston 9015E case is both `LD Anode (+)` and `RF+ Case Ground`, mount it on a thermally conductive **electrically insulating pad** (*Sil-Pad* / Kapton) with nylon screw bushings. Use a **dual DC-Block** (inner + outer) on the SMA/K RF port when injecting external RF signals.
* **Desoldering Protocol:** Grounded ESD wrist strap, 320–350 °C iron, max 2–3 s per pin alternating non-adjacent pins, temporary shorting clip between Pin 3 and Case during transfer (remove before powering up)[cite: 5].

## 4. Lab Testing Protocol & Current Status
* **Pre-implementation Verification:** Refer to [`Lab_Protocol/Laboratory Testing Protocol - Thorlabs PRO8000 and Xeston 9015E DML.pdf`](Lab_Protocol/Laboratory%20Testing%20Protocol%20-%20Thorlabs%20PRO8000%20and%20Xeston%209015E%20DML.pdf)[cite: 4] for step-by-step multimeter and **dummy load** checks (two 1N4007 diodes in series for LD polarity, 10 kΩ resistor for thermistor verification at ~25.0 °C). Settings on the PRO8000/ITC8052 auto-save to non-volatile memory upon exiting each submenu with `ESC`[cite: 5].
* **Next Step:** Physical implementation and new beat-spectrum measurement campaign to confirm removal of the 205 kHz spur[cite: 5].
