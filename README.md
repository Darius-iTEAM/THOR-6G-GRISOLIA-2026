# THOR-6G-GRISOLIA-2026

**Novel Photonics Technologies Based on DMLs for Sub-THz Band Communications Applied to 6G Networks**

![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![Program](https://img.shields.io/badge/Program-GVA%20Santiago%20Grisol%C3%ADa-green)
![Project](https://img.shields.io/badge/Project-THOR--6G--GRISOLIA--2026-orange)

This repository centralizes the technical documentation, experimental architectures, device characterization, simulations, and control code for the **THOR-6G-GRISOLIA-2026** predoctoral research project carried out at the **Universitat Politècnica de València (UPV - ITEAM)**[cite: 1, 4].

---

## 🎯 General Objective & Specific Objectives

### General Objective
To design, model, implement, and validate photonic solutions based on **Directly Modulated Lasers (DMLs)** for the generation and transmission of signals in the **sub-THz** band, integrating them into heterogeneous **6G** communication architectures. The project demonstrates a simple, scalable, and low-cost approach through optical heterodyning and microwave photonics to meet demands exceeding 100 Gb/s with low latency and high energy efficiency[cite: 1].

### Specific Objectives
* **Review and modeling:** State-of-the-art review, use-case identification, requirements definition, mathematical modeling, and simulation of systems using independent lasers for sub-THz generation.
* **Experimental implementation:** Design and assembly of DML-based photonic links, characterization of optical and sub-THz links, degradation analysis (phase noise, chirp), and optimization.
* **Signal processing and automation:** Development of routines for data acquisition and processing, statistical analysis, and experimental validation.
* **Integration into heterogeneous 6G networks:** Development of experimental demonstrators and integration into heterogeneous networks during the international research stay at the *Czech Technical University* (Prague) under the supervision of Stanislav Zvanovec's group.
* **Scientific dissemination:** Publication of results in JCR-indexed journals, contributions to international conferences, and drafting of the Doctoral Thesis[cite: 1].

---

## 📁 Repository Map

Click any folder below to inspect its dedicated documentation, diagrams, datasheets, and raw measurement logs:

| Folder | Description | Status |
| :--- | :--- | :--- |
| **[`01_Architecture/`](01_Architecture/)** | Conducted and Free-Space Wireless F-band (94–140 GHz) system architectures. | ✅ Active |
| **[`02_DML_Phase_Noise_Solution/`](02_DML_Phase_Noise_Solution/)** | Diagnosis of ~205 kHz TEC PWM phase noise, driver decoupling, and Thorlabs PRO8000 / ITC8052 setup. | 🟡 Dummy-Load Validation |
| **[`03_Hardware_THOR6G/`](03_Hardware_THOR6G/)** | Complete inventory and datasheets for lasers, controllers, RF/sub-THz components, and instruments. | ✅ Active |
| **[`04_Software_THOR6G/`](04_Software_THOR6G/)** | MATLAB DSP scripts and OptiSystem 24.0 simulation notes. | 🟡 Expanding |
| **[`05_Measurements/`](05_Measurements/)** | Chronological raw captures (`.DAT` / `.PNG`) of spectra, EVM, and QPSK constellations. | ✅ Active |

---

## System Architecture Overview

<p align="center">
  <img src="01_Architecture/THOR%20Architecture.jpg" alt="THOR-6G-GRISOLIA-2026 System Architecture" width="850"/>
</p>

The testbed supports two primary experimental configurations via optical heterodyning between a **Tunable Laser (Tunable Laser 3)** and a **DML** modulated by a **Vector Signal Generator (VSG)**:
1. **Conducted Measurement:** Optical generation → waveguide filtering (WR-10) → spectrum analysis.
2. **Free-Space Wireless Measurement:** Optical generation → W-band amplification → F-band wireless link (94–140 GHz) → envelope detection & spectrum analysis[cite: 3].

> **Current Lab Milestone:** Validating the **Thorlabs PRO8000** mainframe (Slot 3, **ITC8052** module) using a dummy load prior to connecting the decoupled **Xeston 9015E** DMLs in constant-current (**ACC**) mode to eliminate the ~205 kHz TEC PWM phase-noise spur[cite: 5].

---

## Research Team

* **Principal Investigators:** Dr. Beatriz Ortega Tamarit, Dr. José Mora Almerich.
* **Predoctoral Researcher (Author):** Darío Guamán Cuenca (GVA Santiago Grisolía Program).
* **Research Team:** Dr. Vicenç Almenar Terré, Dr. Javier Valls, Dr. Vicente Torres, Jaime Romero Huedo, Álvaro Cárcel Montero[cite: 1].
