# ☀️ Solar-Powered EV Charging Station with Battery Energy Storage (BESS)

<p align="left">
  <img src="https://img.shields.io/badge/MATLAB-Simulink_R2024b-0076A8?style=for-the-badge&logo=mathworks&logoColor=white" alt="MATLAB/Simulink" />
  <img src="https://img.shields.io/badge/Simscape-Specialized_Power_Systems-blue?style=for-the-badge" alt="Simscape Electrical" />
  <img src="https://img.shields.io/badge/Altium_Designer-24-A6192E?style=for-the-badge&logo=altiumdesigner&logoColor=white" alt="Altium Designer" />
  <img src="https://img.shields.io/badge/Control-Closed--Loop_PI_%26_Cascade-success?style=for-the-badge" alt="Control Systems" />
  <img src="https://img.shields.io/badge/Domain-Power_Electronics_%26_Microgrid-critical?style=for-the-badge" alt="Power Electronics" />
  <img src="https://img.shields.io/badge/Alexandria_University-Faculty_of_Engineering-003366?style=for-the-badge" alt="Institution" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License: MIT" />
</p>

**Evidence level:** Full-scale values are Simulation Results; Measured Results cover scaled-prototype current tracking only (0.20–0.60 A); cloud-deficit, night and curtailment regimes are Design Intent.

> **Graduation Project — Defended 2026** — Faculty of Engineering, Alexandria University — Department of Electrical Engineering (Electrical Power and Machines).  
> **Thesis Title:** *Integration of Photovoltaic Systems and Energy Storage for Electric Vehicle Charging Station*.  
> **Academic Supervisor:** Prof. Dr. Ahmed Abbas El Serougi

<p align="left">
  <a href="https://linkedin.com/in/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/LinkedIn-Abd_El--Rhman_Saad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/GitHub-Abd--El--Rhman--Saad-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="mailto:abdelrhmanmsaad22@gmail.com">
    <img src="https://img.shields.io/badge/Email-abdelrhmanmsaad22%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

> **My Role (Abd El-Rhman Muhammad Saad):** Sole designer of the **Two-Quadrant Chopper** PCB; built and bench-tested it; reviewed and manually reworked the **Interleaved Boost** board; assembled the **EV Buck Charger**; reviewed and debugged embedded PWM firmware (written primarily by teammate Mai Nagah Ali); and built an independent Simulink model of the BESS/2Q chopper subsystem.

### Table of Contents
- [Master Architecture Overview](#-master-architecture-overview)
- [Executive Summary & Specifications](#-executive-summary--key-engineering-specifications)
- [Energy Management System (EMS)](#-energy-management-system-ems--power-balancing)
- [Results Summary (Evidence-Indexed)](#results-summary-evidence-indexed)
- [Modular Repository Tour](#-interactive-modular-repository-tour)
- [Hardware Prototyping & Bench Testing](#-hardware-prototyping--bench-testing)
- [Documentation & Quickstart](#-project-documentation--academic-thesis)
- [Team, Supervision & Individual Contribution](#-engineering-team--academic-supervision)
- [Limitations](#-limitations)

---

## 🏛️ Master Architecture Overview

The repository documents the complete end-to-end engineering lifecycle of a **standalone, off-grid solar-powered Electric Vehicle (EV) charging microgrid**. The system coordinates a high-efficiency Photovoltaic (PV) array, an Interleaved Boost Converter with Perturb & Observe (P&O) MPPT, a centralized regulated $600.0\text{ V}$ DC-Link bus, a bidirectional Class-C Two-Quadrant Chopper interfacing stationary Battery Energy Storage (BESS), and a fast-acting Synchronous Buck Converter charging an EV battery pack.

<p align="center">
  <img src="6_Full_System_Integration/images/System_00_Root_Solar_EV_BESS_Full_Sys_Full_Overview.png" width="95%" alt="Complete Microgrid Closed-Loop Architecture" />
</p>

---

## 📌 Executive Summary & Key Engineering Specifications

Grid-independent EV charging stations face the dual challenges of intermittent solar irradiance and dynamic, high-power vehicle load steps. This project bridges rigorous **mathematical modeling** (state-space averaging, non-ideal parasitic compensation, discrete bilinear Z-domain transformation), **MATLAB/Simulink simulation models**, and practical **hardware prototyping** (Altium Designer two-layer PCBs, ATmega328P embedded Timer 1 firmware, and bench-tested prototypes).

### Master System Specifications

| Technical Metric | Full-Scale Simulation | Scaled Hardware Prototype | Engineering Status |
| :--- | :---: | :---: | :--- |
| **Common DC-Link Bus** | **$600.0\text{ V DC}$** | $12.0\text{ V} - 24.0\text{ V}$ | Regulated via BESS cascade control (settles at $600.0\text{ V}$ in simulation) |
| **Solar PV Generation** | **$\approx 8.5\text{ kW}$** ($8,491\text{ W}$ Scope / $\approx 8.52\text{ kW}$ Thesis) | 12V / 10W Emulated Source | P&O MPPT tracking knee of P-V curve at $V_{mp} = 243.6\text{ V}$ |
| **Interleaved Boost Stage** | Dual-Phase, $180^\circ$ Phase Shift | Dual $2.0\text{ mH}$ E-Core Power Chokes | $49.1\% / 50.9\%$ current sharing (Simulation Results); reduces input current ripple and doubles its effective frequency |
| **BESS Energy Buffer** | **$3.48\text{ kW}$** Deficit / $+4.50\text{ kW}$ Surplus | $7.4\text{ V}$ ($2.55\text{ Ah}$) 2S Li-ion | Synchronous bidirectional power flow (Buck charge / Boost discharge) |
| **EV Charging Power** | **$50\text{ kW}$** Utility Sizing (open-loop) / **$4.07\text{ kW}$** Fast Track (Surplus) / **$12.0\text{ kW}$** Load-Step Deficit ($3.48\text{ kW}$ BESS support) | $3.7\text{ V} / 0.74\text{ A}$ Prototype | Dual-loop automatic CC→CV transition |
| **Transient Settling Time** | **$< 0.5\text{ s}$** (Simulation Results) | Not measured | Voltage overshoot bounded below $0.7\%$ ($\approx 0.63\%$, $603.8\text{ V}$ peak — Simulation Results) |
| **Switching Frequency** | $10.0\text{ kHz}$ to $20\text{ kHz}$ | **$10.0\text{ kHz}$** | ATmega328P Timer 1 Phase-Correct PWM (dead-time set by IR2111 hardware driver; see datasheet note) |

> **Engineering Note on Simulation vs. Thesis Reporting:** Simulation values are read directly from the full microgrid model scopes: $V_{mp} \cdot I_{mp} = 243.6\text{ V} \times 34.86\text{ A} = 8,491.9\text{ W}$ generation, $P_{\text{EV}} = 4,068.0\text{ W}$, and $P_{\text{storage}} = +4,498.0\text{ W}$ (surplus charging). In the load-step deficit case ($P_{\text{PV}} \approx 8.5\text{ kW}$), EV charging draws $12.0\text{ kW}$ with $3.48\text{ kW}$ injected by the BESS (distinct from the conceptual cloud-deficit regime where $P_{\text{PV}} < 4\text{ kW}$). Note that the full-scale BESS simulation power ($+4,498\text{ W}$ surplus) is separate from the scaled bench prototype pack ($7.4\text{ V} / 2.55\text{ Ah} \approx 19\text{ Wh}$). The $50\text{ kW}$ rating represents the utility-scale open-loop fast-charger design stage in Module 4. **800 V grid-tied cases are a separate thesis study, not the final off-grid architecture.** The project thesis text reports rounded nominal figures of $\approx 8.52\text{ kW}$ solar capacity, $\approx 4\text{ kW}$ EV charging load, and $\approx 3.48\text{ kW}$ BESS deficit support.

---

## ⚖️ Energy Management System (EMS) & Power Balancing

The operational nucleus of the microgrid is the instantaneous conservation of energy at the common DC-link capacitor node:

$$P_{\text{PV}}(t) = P_{\text{EV}}(t) + P_{\text{BESS}}(t) + P_{\text{loss}}(t)$$

Under Kirchhoff's Current Law (KCL) at the central $600.0\text{ V}$ bus node:

$$C_{\text{dc}} \frac{d V_{\text{DC}}}{d t} = I_{\text{boost,out}}(t) - I_{\text{chopper,in}}(t) - I_{\text{buck,in}}(t) \approx 0$$

```text
       ┌─────────────────────────────────────────┐
       │    Solar PV Generation (full-scale sim) │
       │               P_PV = 8,491 W            │
       └────────────────────┬────────────────────┘
                            │
                            ▼
       ┌─────────────────────────────────────────┐
       │      Common DC-Link Bus (600.0 V)       │
       └────────────┬───────────────┬────────────┘
                    │               │
     +4,498 W charge│▲              ▼ Load Power
    (3.48 kW disch. ││ into bus)    
       ┌────────────────────────┐  ┌────────────────────────┐
       │   BESS 2Q Converter    │  │  EV Buck Charger       │
       │    (full-scale sim)    │  │  (CC/CV Mode: 4,068 W) │
       └────────────────────────┘  └────────────────────────┘

       Separate Scaled Hardware Prototype (Bench Test Only):
       [12–24 V DC Bus] ◄──► [7.4 V / 2.55 Ah Li-ion Pack] ◄──► [0.20–0.60 A Load]
```

### Dynamic EMS Operational Regimes & Power Flow (Operational Concept / Design Intent)

The supervisory EMS architecture governs power balance across four conceptual operating regimes (thresholds illustrative). **Solar surplus and load-step deficit were simulated; the cloud-deficit regime is Design Intent.**

| Operational Regime | Generation vs. Load Condition | Converter Interactions & Power Flow Direction | DC-Link Voltage Regulation Mechanism |
| :--- | :--- | :--- | :--- |
| **Regime 1: Solar Surplus** | $P_{\text{PV}} > P_{\text{EV}}$<br>($G \ge 800\text{ W/m}^2$, $SOC < 95\%$) | • **PV:** Maximum Power Point Tracking ($8,491\text{ W}$)<br>• **EV:** Regulated Fast Charging ($4,068\text{ W}$)<br>• **BESS:** **Buck Charging** absorbs $+4,498\text{ W}$ surplus | BESS outer PI voltage controller modulates high-side switch $Q_1$, clamping bus tightly at $600.0\text{ V}$. |
| **Regime 2: Cloud Deficit** | $P_{\text{PV}} < P_{\text{EV}}$<br>($G \le 400\text{ W/m}^2$, $SOC > 20\%$) | • **PV:** Degraded harvesting ($P_{\text{PV}} < 4\text{ kW}$)<br>• **EV:** Uninterrupted constant current charging<br>• **BESS:** **Boost Discharging** injects up to $3.48\text{ kW}$ | BESS controller rapidly reverses current flow ($I_B < 0$), preventing DC bus voltage sag through bidirectional buffering. |
| **Regime 3: Autonomous Night** | $P_{\text{PV}} = 0$<br>(Night operation, $SOC > 20\%$) | • **PV:** Zero generation (Boost converter idle)<br>• **EV:** Charging *would* be sustained by BESS *(Design Intent)*<br>• **BESS:** *Would* act as sole voltage-forming source ($P_{\text{BESS}} = -P_{\text{EV}}$) | *Design Intent:* BESS would maintain $600.0\text{ V}$ until reaching the $20\%$ SoC limit ($80\%$ DoD). |
| **Regime 4: Full Charge Curtailment** | $P_{\text{PV}} > P_{\text{EV}}$<br>($SOC_{\text{BESS}} \ge 95\%$, $I_{\text{EV}} = 0$) | • **PV:** *Would* curtail MPPT power ($V_{\text{pv}} \to V_{\text{oc}}$) *(Design Intent)*<br>• **EV:** Disconnected or fully charged<br>• **BESS:** *Would* enter float mode ($I_B \approx 0\text{ A}$) | *Design Intent:* MPPT sweep would move away from $V_{mp}$ to limit DC bus overvoltage. |

### Results Summary (Evidence-Indexed)

| Metric / Operating Case | Value | Scale | Evidence Type | Source in Repository |
| :--- | :---: | :---: | :--- | :--- |
| PV Theoretical Nominal ($P_{\text{max}}$) | **$8,520\text{ W}$** | Full-Scale | `Calculated` | `section5_1.tex:66–71`, `section5_4.tex:405` |
| PV Central Boost (no shading) | **$8,419\text{ W}$** | Full-Scale | `Simulation Results` | `section5_1.tex:258` |
| PV Interleaved Boost (no shading) | **$8,490\text{ W}$** | Full-Scale | `Simulation Results` | `section5_1.tex:666` |
| PV Grid-Tied ($I_{\text{batt}} = 10\text{ A}$, $800\text{ V}$ DC link) | **$8,476\text{ W}$** | Full-Scale | `Simulation Results` | `section5_4.tex:265` |
| PV Grid-Tied ($I_{\text{batt}} = 30\text{ A}$, $800\text{ V}$ DC link) | **$8,492\text{ W}$** | Full-Scale | `Simulation Results` | `section5_4.tex:339` |
| PV Integrated Model Snapshot ($V_{mp} \cdot I_{mp}$) | **$8,491.9\text{ W}$** | Full-Scale | `Simulation Results` | `Scope_14_Pmppt_Power.png` |
| EV Load / BESS Surplus (Integrated) | **$4,068\text{ W}$ / $+4,498\text{ W}$** | Full-Scale | `Simulation Results` | `Scope_5_PEV_Power.png`, `Scope_2_Pstorage_Power.png` |
| Closed-Loop Current Tracking ($0.20–0.60\text{ A}$) | **$0.19–0.58\text{ A}$** | Prototype (`12–24 V`) | `Measured Results` | Thesis Table 6.1 (`0.19 A`, `0.29 A`) & `5_Hardware_and_PCB_Design/images/reading_*.png` (`0.29–0.58 A`; `0.19 A` is from Table 6.1, not `reading_*.png`) |
| Autonomous Night & Full-Charge Curtailment | Regimes 3 & 4 | Conceptual | `Design Intent` | Supervisory EMS specification only |

### Quantitative Power Equilibrium Results

Scope-snapshot power balance (single capture):
* **Total Instantaneous Generation ($P_{\text{gen}}$):** $V_{mp} \cdot I_{mp} = 243.6\text{ V} \times 34.86\text{ A} = \mathbf{8,491.9\text{ W}}$
* **Total Instantaneous Demand ($P_{\text{load}}$):** $P_{\text{EV}} + P_{\text{BESS}} = 4,068.0\text{ W} + 4,498.0\text{ W} = \mathbf{8,566.0\text{ W}}$
* **Power Balance (Single Scope Snapshot):** $P_{\text{gen}} = 8{,}491.9\text{ W}$ vs $P_{\text{EV}} + P_{\text{BESS}} = 8{,}566.0\text{ W}$; the $\approx 0.9\%$ residual in this single snapshot has not been further analysed. The graduation thesis reports the rounded steady-state nominal balance: $\approx 8.52\text{ kW} \approx 4.0\text{ kW}\text{ (EV)} + 4.52\text{ kW}\text{ (BESS)}$.

---

## 🚀 Interactive Modular Repository Tour

The repository is structured into six modular engineering directories matching the project's physical subsystems:

| Directory | Core Technical Scope | Primary Simulation Model | Key Hardware & Design Assets |
| :--- | :--- | :--- | :--- |
| [**`1_PV_Modeling_and_MPPT`**](1_PV_Modeling_and_MPPT/) | Single-diode PV modeling, P&O algorithm, Incremental Conductance benchmark, and partial shading check. | `MPPT_PO1.slx`<br>`pv_curves.slx` | [`Thesis_Listing_6.1_MPPT_Interleaved_Boost.ino`](Firmware/Thesis_Listing_6.1_MPPT_Interleaved_Boost/Thesis_Listing_6.1_MPPT_Interleaved_Boost.ino)<br>13 parameter baseline |
| [**`2_Interleaved_Boost_Converter`**](2_Interleaved_Boost_Converter/) | 2-phase interleaved boost converter sizing, input ripple cancellation ($180^\circ$ phase shift), and central vs. string comparison. | `Interleaved_Boost_Thevenin_Equivalent.slx`<br>`Interleaved_Boost_Thevenin_Full_Control_ForDesign.slx`<br>`Interleaved_Boost_Source_Open_Loop.slx` | Mathematical ripple proofs ($D \le 0.5$ and $D > 0.5$)<br>600 V / 8.5 kW sizing |
| [**`3_BESS_and_2Q_Chopper`**](3_BESS_and_2Q_Chopper/) | Class-C bidirectional chopper, cascaded voltage PI + hysteresis current control, and bilinear Tustin discretization. | `BESS_2Q_All_Cases_Pro.slx`<br>`chopper_actual_rating.slx` | Embedded MATLAB Function source code<br>6-case benchmark matrix |
| [**`4_EV_Buck_Charger`**](4_EV_Buck_Charger/) | Synchronous step-down buck charger, non-ideal parasitic compensation ($D_u \approx 39.75\%$), and automated CC-to-CV transition. | `Buck_Closed_Loop_CCCV_Charger.slx`<br>`Buck_Prototype_Current_Control.slx` | Non-ideal volt-second derivation<br>Dual-loop state machine |
| [**`5_Hardware_and_PCB_Design`**](5_Hardware_and_PCB_Design/) | Complete Altium Designer projects, Star Grounding layout, ATmega328P Timer 1 C++ firmware, and bench multimeter testing. | `Two_Quadrant_Chopper.zip`<br>`Buck_Converter.zip` | 10 kHz Phase-Correct PWM code<br>12 images |
| [**`6_Full_System_Integration`**](6_Full_System_Integration/) | Master closed-loop microgrid coordination, EMS power balance check, and full-system telemetry scopes. | `Solar_EV_BESS_Full_Sys.slx` | 28 level-1/2 schematics & scopes<br>Instantaneous power displays |
| [**`Firmware`**](Firmware/) | Thesis firmware listings (§6.1.5, §6.2.5), MATLAB controller functions (§5.1.3.1, §5.5.2), and bench telemetry sketch. | `Thesis_Listing_6.1_MPPT_Interleaved_Boost.ino`<br>`Thesis_Listing_6.3_Buck_FixedPoint_PI_ISR.ino` | Embedded C++ / Arduino sketches (incl. `Bench_Telemetry_Sketch_2Q_PI.ino` & `Thesis_Listing_6.2`)<br>Embedded MATLAB Functions |

---

## 🔬 Hardware Prototyping & Bench Testing

Beyond numerical simulation, functional converter prototypes were designed in **Altium Designer**, fabricated, and bench-tested; closed-loop current tracking was measured from $0.20$ to $0.60\text{ A}$:

### Laboratory Instrumentation & Semiconductor Baseline

* **Switching Stage:** IRFP260N Power MOSFETs ($200\text{ V}$, $50\text{ A}$, $R_{\text{DS(on)}} = 0.04\ \Omega$) mounted on extruded aluminum heatsinks.
* **Gate Drive Circuitry:** IR2111 half-bridge gate drivers (datasheet typical internal dead-time $\approx 650\text{ ns}$, max $820\text{ ns}$ — confirm against purchased lot) paired with 6N139 optocouplers (standard 6N139 rated $3750\text{ V}_{\text{RMS}}$; confirm exact part suffix).
* **Feedback Sensing:** ACS712-05B linear Hall-effect current sensor ($185\text{ mV/A}$ sensitivity) with hardware RC low-pass filtering.
* **Digital Signal Generation:** Bare-metal ATmega328P 16-bit Timer 1 configured in Phase-Correct PWM mode, generating a clean $10.0\text{ kHz}$ carrier ($\text{TOP} = 800$).

### Experimental Closed-Loop Current Tracking Results

Bench current tracking combines thesis Table 6.1 ($0.20\text{ A}$, $0.30\text{ A}$, and $0.40\text{ A}$ nominal baseline) with extended laboratory multimeter photos in [`5_Hardware_and_PCB_Design/images/`](5_Hardware_and_PCB_Design/images/) ($0.30\text{ A}$, $0.40\text{ A}$, $0.50\text{ A}$, and $0.60\text{ A}$). The $0.40\text{ A}$ bench photo (UNI-T UT33D+) reads $0.38\text{ A}$ ($-5.0\%$), whereas Thesis Table 6.1 (UT89X / serial log) records $0.40\text{ A}$ ($0.0\%$). Worst-case relative error on the UT33D+ bench photo set is $-5.0\%$:

| Current Setpoint ($I_{\text{ref}}$) | Multimeter Reading ($I_{\text{meas}}$) | Absolute Error ($\Delta I$) | Relative Error | Source / Results Reference |
| :---: | :---: | :---: | :---: | :--- |
| **$0.20\text{ A}$** | **$0.19\text{ A}$** | $-0.01\text{ A}$ | **$-5.0\%$** | Thesis Table 6.1 baseline |
| **$0.30\text{ A}$** | **$0.29\text{ A}$** | $-0.01\text{ A}$ | **$-3.3\%$** | Thesis Table 6.1 & bench photo (`reading_0_3A.png`) |
| **$0.40\text{ A}$** | **$0.38\text{ A}$** | $-0.02\text{ A}$ | **$-5.0\%$** | Bench photo (`reading_0_4A.png`); nominal setpoint |
| **$0.50\text{ A}$** | **$0.48\text{ A}$** | $-0.02\text{ A}$ | **$-4.0\%$** | Bench photo (`reading_0_5A.png`) |
| **$0.60\text{ A}$** | **$0.58\text{ A}$** | $-0.02\text{ A}$ | **$-3.3\%$** | Bench photo (`reading_0_6A.png`) |

<p align="center">
  <img src="5_Hardware_and_PCB_Design/images/all_hardware_system.png" width="90%" alt="Laboratory Hardware Experimental Bench Setup" />
</p>

---

## 📘 Project Documentation & Academic Thesis

The comprehensive academic documentation for this graduation project is compiled and archived in the [`Docs/`](Docs/) directory:

* **Complete Academic Book (PDF):** [`Docs/Final Graduation Project Documentation - 2026.pdf`](Docs/Final%20Graduation%20Project%20Documentation%20-%202026.pdf)
* **Full LaTeX Source Code:** [`Docs/LaTeX_Source/`](Docs/LaTeX_Source/) (contains all chapter `.tex` sources, figures, and hand-authored `thebibliography` citations in `references.tex`).

---

## 💻 Quickstart & Simulation Execution Guide

### Software & Toolchain Prerequisites

1. **MATLAB / Simulink:** Version R2024b (or later) with **Simscape Electrical** (Specialized Power Systems).
2. **PCB Design & EDA:** **Altium Designer 24** (or standard Gerber viewer / CAMtastic for manufacturing outputs).
3. **Embedded Firmware Development:** Arduino IDE 2.x or PlatformIO with AVR toolchain for ATmega328P.

### Steps to Run the Integrated System

1. Clone the repository to your local workstation:
   ```bash
   git clone https://github.com/Abd-El-Rhman-Saad/solar-ev-charging-station-bess.git
   cd solar-ev-charging-station-bess
   ```
2. Launch MATLAB and navigate to the integrated model directory:
   ```matlab
   cd('6_Full_System_Integration')
   open('Solar_EV_BESS_Full_Sys.slx')
   ```
3. Check the solver configuration: the live `.slx` XML records global `SolverName = VariableStepAuto` (`FixedStep = auto`, `StopTime = 1 s`, `RelTol = 1e-3`), alongside the local `powergui` **Discrete** block configuration.
4. Run the simulation (`Ctrl+T`). Once completed, inspect all instantaneous powers, voltages, and currents via the root canvas **DISPLAYS** and **SCOPES** blocks.

---

## 👥 Engineering Team & Academic Supervision

Developed as a Senior B.Sc. Graduation Project by a dedicated team of electrical engineers:

* **Abd El-Rhman Muhammad Saad**
* **Nour El-Deen Mohamed Fathy**
* **Mai Nagah Ali**
* **Mariam Mamdouh Ibrahim**
* **Rewan Amr Mahmoud**
* **Rwan Mohamed Abd-Elmokhtar**
* **Yasmeen Salah Khobeez**
* **Youssef Ebrahim Abd El-Sattar**

> *Note: The official project book lists nine members; the credits above cover the eight who contributed to the work described.*

**Academic Supervisor:**  
**Prof. Dr. Ahmed Abbas El Serougi** — Professor of Electrical Power and Machines, Faculty of Engineering, Alexandria University.

---

### 👤 Individual Contribution & Technical Scope

**Abd El-Rhman Muhammad Saad — Hardware Design, Review & Bench Testing:**

| Board | Role |
| :--- | :--- |
| **Two-Quadrant Chopper** | Sole designer: schematic and PCB layout in Altium Designer; also assembled, soldered, and bench-tested the board. |
| **Interleaved Boost Converter** | Reviewed the sub-team's design and corrected errors; after fabrication, reworked the printed board by hand to resolve a layout error and tight component spacing: tracks were cut and the connections were re-made with jumper wires and trimmed component leads, some on the same layer and some bridged between the two copper layers. |
| **EV Buck Charger** | Reviewed the design and advised on it; assembled and soldered the board. |

* **Firmware:** Debugged and reviewed the embedded control firmware (written primarily by teammate Mai Nagah Ali), identifying errors and applying fixes during bench testing.
* **Simulation:** Built an independent Simulink model of the BESS / two-quadrant chopper system; the team cross-reviewed each other's models and converged on the final integrated model.

#### 🛠️ Key Technical Challenges Addressed by Abd El-Rhman:

1. **Optocoupler Logic Inversion (Design Fact):**
   * *Circuit Behavior:* The 6N139 common-emitter optocoupler configuration inverts microcontroller logic (logic LOW turns driver input HIGH).
   * *Implementation Fact:* The gate driver stage is inverted, so the control firmware computes the effective duty cycle as $D_{\text{effective}} = \frac{\text{TOP} - \text{OCR1A}}{\text{TOP}}$, with `OCR1A` constrained within `[50, TOP_PWM - 50]` to bound effective duty between $\approx 6\% \text{ and } 94\%$.
2. **Grounding & Noise Mitigation (Design Architecture):**
   * *Design Context:* Rapid $di/dt$ switching pulses from the IRFP260N MOSFETs can couple high-frequency switching transients into sensitive analog measurement lines.
   * *Engineering Implementation:* Architected a dedicated Star Grounding scheme segregating Power Ground (PGND) from Signal Ground (AGND) with a single-point connection at the bulk DC link capacitor.
3. **Switching Frequency & Audible Whine:**
   * *Observation:* An audible whine was observed from the 2.0 mH E-core choke under the Arduino default PWM frequency ($\approx 490\text{ Hz}$).
   * *Resolution:* The whine was no longer noticeable on the bench after the firmware was set to the $10.0\text{ kHz}$ design frequency.

#### 📊 Practical Competency & Artifact Mapping:

| Core Competency | Tools & Methods Applied | Artifact in Repository |
| :--- | :--- | :--- |
| **Power PCB Design & Rework** | Altium Designer 24, Star Grounding, Manual PCB Rework | [`5_Hardware_and_PCB_Design/`](5_Hardware_and_PCB_Design/) |
| **Firmware Review & Bench Debugging** | Embedded C++, AVR Timer 1 Registers, Serial Telemetry | [`5_Hardware_and_PCB_Design/README.md`](5_Hardware_and_PCB_Design/README.md) |
| **Closed-Loop Converter Modeling** | Simscape Electrical, Cascade PI, Bidirectional Chopper | [`3_BESS_and_2Q_Chopper/`](3_BESS_and_2Q_Chopper/) |

---

## ⚠️ Limitations

- **Scaled hardware prototype vs. full-scale simulation:** Laboratory bench tests were performed on scaled converter prototypes (12–24 V DC bus, 0.20–0.60 A current tracking) rather than at the full-scale 600 V / 8.52 kW simulation rating.
- **EMS operating regimes:** Solar surplus and load-step deficit were simulated; the cloud-deficit regime is Design Intent. Autonomous night and full-charge curtailment regimes are also Design Intent.
- **800 V grid-tied study:** 800 V grid-tied cases are a separate thesis study, not the final off-grid architecture.
- **PCB manufacturing outputs:** Altium Designer two-layer PCB project archives are included in `5_Hardware_and_PCB_Design/`, while standalone Gerber files are not archived separately.

---

## 👤 Author Contact

<p align="left">
  <a href="https://linkedin.com/in/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/LinkedIn-Abd_El--Rhman_Saad-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Abd-El-Rhman-Saad">
    <img src="https://img.shields.io/badge/GitHub-Abd--El--Rhman--Saad-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <a href="mailto:abdelrhmanmsaad22@gmail.com">
    <img src="https://img.shields.io/badge/Email-abdelrhmanmsaad22%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
