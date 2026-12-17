# THOR-6G-GRISOLIA

**Novel Photonics Technologies Based on DMLs for Sub-THz Band Communications Applied to 6G Networks**

![Status](https://img.shields.io/badge/Status-In%20Development-blue)
![Program](https://img.shields.io/badge/Program-GVA%20Santiago%20Grisol%C3%ADa-green)
![Project](https://img.shields.io/badge/Framework%20Project-HETERODYNE%20(PID2024--1616240B--100)-orange)

This repository centralizes the technical documentation, experimental architectures, device characterization, simulations, and control code for the predoctoral research project carried out at the **Universitat Politècnica de València (UPV - ITEAM)**.

---

## 🎯 General Objective & Specific Objectives

### General Objective
To design, model, implement, and validate photonic solutions based on **Directly Modulated Lasers (DMLs)** for the generation and transmission of signals in the **sub-THz** band, integrating them into heterogeneous **6G** communication architectures. This work aligns with the **PID2024-1616240B-100 (HETERODYNE)** project, demonstrating a simple, scalable, and low-cost approach through optical heterodyning and microwave photonics to meet demands exceeding 100 Gb/s with low latency and high energy efficiency.

### Specific Objectives
* **Review and modeling:** State-of-the-art review, use-case identification, requirements definition, mathematical modeling, and simulation of systems using independent lasers for sub-THz generation.
* **Experimental implementation:** Design and assembly of DML-based photonic links, characterization of optical and sub-THz links, degradation analysis (phase noise, chirp), and optimization.
* **Signal processing and automation:** Development of routines for data acquisition and processing, statistical analysis, and experimental validation.
* **Integration into heterogeneous 6G networks:** Development of experimental demonstrators and integration into heterogeneous networks during the international research stay at the *Czech Technical University* (Prague) under the supervision of Stanislav Zvanovec's group.
* **Scientific dissemination:** Publication of results in JCR-indexed journals, contributions to international conferences, and drafting of the Doctoral Thesis[cite: 1].

---

## 📁 Repository Structure

```text
THOR-6G-GRISOLIA/
├── 01_Architecture/             # Architecture diagrams (Visio, PNG) and link descriptions
├── 02_DML_Phase_Noise_Solution/ # 205 kHz noise analysis, driver decoupling, and PRO8000 setup
│   ├── Datasheets/              # Xeston 9015E, XGT8011-001D, Thorlabs PRO8000
│   ├── Diagrams/                # DML - Thorlabs PRO8000 connection diagrams (v1, v2, v3)
│   └── Lab_Protocol/            # Lab testing protocol for pre-implementation validation (Dummy Load)
├── 03_Hardware_THOR6G/          # Inventory and datasheets for all devices and instruments
├── 04_Software_THOR6G/          # MATLAB scripts, OptiSystem projects, and automation code
├── 05_Measurements/             # Spectrum, EVM, and constellation captures (.DAT / .PNG)
└── README.md
