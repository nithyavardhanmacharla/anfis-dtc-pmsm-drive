# ANFIS-Based Direct Torque Control (DTC) for PMSM Drives

This repository contains the MATLAB/Simulink models, Sugeno Fuzzy Inference System (`.fis`) files, and full project report for an **Adaptive Neuro-Fuzzy Inference System (ANFIS) based Direct Torque Control (DTC)** strategy for a **Permanent Magnet Synchronous Motor (PMSM)** drive.

> **Internship Project** — Carried out at **Research Centre Imarat (RCI), DRDO**, Hyderabad, under the guidance of **Mr. Laxman** (Scientist 'E'), by **Vishwanatham Akshar** and **Macharla Nithya Vardhan** (Department of Electrical Engineering, University College of Engineering (A), Osmania University, Hyderabad).

---

## Overview

Conventional Direct Torque Control (DTC) uses discrete hysteresis comparators for torque and stator-flux errors, which introduces variable switching frequency, torque ripple, and flux ripple. This project replaces the conventional hysteresis comparators with a **Sugeno-type Fuzzy Logic Controller** (`sugenotype2`) integrated with **Stateflow** sector detection and switching logic, driving a Simscape Electrical **Specialized Power Systems** inverter and PMSM plant.

### Control Architecture

1. **Power Stage (Simscape Electrical / Specialized Power Systems)**
   - DC voltage source with snubber network
   - 3-arm IGBT/Diode Universal Bridge inverter (`Ron = 1 mΩ`)
   - Three-phase Permanent Magnet Synchronous Motor (PMSM) with step load torque `Tm`
   - Bus Selector routing `ia, ib, ic`, `is_d, is_q`, `Vs_d, Vs_q`, rotor speed `wm`, rotor angle `thetam`, and electromagnetic torque `Te` to scopes and numeric displays

2. **Control Layer (Stateflow + Fuzzy Logic Controller)**
   - **Estimators (Stateflow):** Computes stator flux components (`ψsd`, `ψsq`), flux magnitude `|ψs|`, and electromagnetic torque `Te` from measured `d-q` currents.
   - **Sector Detector (Stateflow):** Computes flux angle via `atan2` and determines the 60° stator-flux sector (`1..6`).
   - **Fuzzy Logic Controller (ANFIS / Sugeno FIS):** Evaluates normalized torque error (`eT = (Tref - Te_est) × 0.2`) and flux error (`eFlux = (ψref - |ψs|_est) × 5.71`) to output switching decision signal `u`.
   - **Switching Table (Stateflow):** Maps `(u, sector)` into a `6×1` boolean gate vector driving the Universal Bridge.

---

## Key Parameters

### PMSM Plant & Simulation Settings

| Parameter | Symbol | Value |
| --- | --- | --- |
| Stator resistance | `Rs` | `2.875 Ω` |
| d-axis inductance | `Ld` | `8.5 mH` |
| q-axis inductance | `Lq` | `8.5 mH` |
| Permanent magnet flux linkage | `ψf` | `0.175 Wb` |
| Pole pairs | `PolePairs` | `4` |
| `powergui` mode / sample time | `Ts` | Discrete, `10 µs` (`1e-5 s`) |
| Simulation stop time | `Tstop` | `0.45 s` |
| Torque reference step | `Tref` | `5 N·m` → `7 N·m` at `t = 0.08 s` |
| Load torque step | `Tm` | `0 N·m` → `3 N·m` at `t = 0.06 s` |
| Stator flux reference | `ψref` | `0.175 Wb` |

### Sugeno FIS Design (`sugenotype1.fis` & `sugenotype2.fis`)

- **Type:** Sugeno (`Version 2.0`), `AND = prod`, `OR = probor`, `Imp = prod`, `Agg = sum`, `Defuzz = wtaver`
- **Inputs (`[-1, 1]`):** `eT` and `eFlux`, each with 3 Gaussian membership functions (`NB`, `ZE`, `PB`; `σ = 0.35`, centers at `-0.7, 0, 0.7`)
- **Rule Base:** 9 fuzzy rules covering all combinations of `(eT, eFlux)`
- **Outputs (`[-1, 1]`):**
  - `sugenotype1.fis`: 3 constant output MFs (`NB = -0.85`, `ZE = 0`, `PB = 0.85`)
  - `sugenotype2.fis`: 9 constant output MFs (`Strong_Decrease = -0.85`, `Moderate_Decrease = -0.55`, `Slight_Decrease_2 = -0.25`, `Slight_Decrease_1 = -0.15`, `Hold = 0`, `Slight_Increase_1 = 0.15`, `Slight_Increase_2 = 0.25`, `Moderate_Increase = 0.55`, `Strong_Increase = 0.85`)

---

## Repository Contents

| File | Description |
| --- | --- |
| [`ansif_simulink_final.slx`](ansif_simulink_final.slx) | Final Simulink model (`R2024a`) implementing ANFIS-DTC for PMSM |
| [`ansif_simulink2.slx`](ansif_simulink2.slx) | Earlier/intermediate Simulink model iteration (`R2024a`) |
| [`sugenotype1.fis`](sugenotype1.fis) | 3-output Sugeno Fuzzy Inference System configuration |
| [`sugenotype2.fis`](sugenotype2.fis) | 9-output Sugeno Fuzzy Inference System configuration used by the final model |
| [`ANFIS_REPORT.pdf`](ANFIS_REPORT.pdf) | Complete 22-page internship project report with mathematical derivations, block details, and scope results |

---

## How to Run

### Requirements
- **MATLAB / Simulink** (`R2024a` or newer)
- **Simscape Electrical** (Specialized Power Systems)
- **Fuzzy Logic Toolbox**
- **Stateflow**

### Steps
1. Open MATLAB and set the Current Folder to this repository directory.
2. **Load the FIS into the MATLAB base workspace** before starting simulation (required because the Fuzzy Logic Controller block references `sugenotype2` by workspace variable name):
   ```matlab
   sugenotype2 = readfis('sugenotype2.fis');
   ```
   *(Optionally load `sugenotype1 = readfis('sugenotype1.fis');` to experiment with the 3-level FIS.)*
3. Open `ansif_simulink_final.slx` in Simulink and click **Run**.
4. Inspect rotor speed (`Display1`), torque & flux errors (`Display2`, `Display3`), three-phase currents (`Scope4`), `d-q` currents (`Scope3`), `d-q` voltages (`Scope5`), rotor angle (`Scope6`), and electromagnetic torque (`Scope7`).
