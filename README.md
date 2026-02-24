
# PyroRec : Computational Framework for Modular Electro-Chemical Separation

**Authors:** Mahomane, R.R.M.
 
**Status:** `Computational Proof-of-Concept`

---

## 📋 Project Overview

This repository contains the physical models, simulation scripts, and data validation sequences for the **PyroRec Modular Electro-Chemical Separator (MECS)**. The system is designed for the pyrochemical recovery of uranium and plutonium from MTR-irradiated LEU/HEU fuel residues (SAFARI-1 type) using a molten salt electrorefining process.

The code validates the **Safety**, **Neutronics**, and **Non-Proliferation** characteristics of the design against IAEA INPRO methodologies and ASTM material acceptance criteria.

---

## 1. ⚛️ Electrochemical Selectivity Model

The core physics engine of this repository models the thermodynamic partitioning of actinides. The separation factor between Uranium (U) and Plutonium (Pu) in the LiCl–KCl eutectic salt at the Liquid Cadmium Cathode (LCC) is governed by the Gibbs free energy difference of the exchange reaction.

### Governing Equations

The separation factor ($\alpha_{U/Pu}$) is calculated as a function of temperature ($T$) and activity coefficients ($\gamma$):

$$
\alpha_{U/Pu} = K_{eq}(T) \cdot \frac{\gamma_{UCl_3} \cdot \gamma_{Pu(Cd)}}{\gamma_{U(Cd)} \cdot \gamma_{PuCl_3}}
$$

The equilibrium constant ($K_{eq}$) is derived from standard thermodynamic data:

$$
\ln K_{eq} = -\frac{\Delta G^\circ}{RT} = -\frac{\Delta H^\circ}{RT} + \frac{\Delta S^\circ}{R}
$$

### Operational Parameters
*   **Electrolyte:** LiCl-KCl Eutectic
*   **Operating Envelope:** $773 \text{ K} \leq T \leq 823 \text{ K}$
*   **Cathode:** Liquid Cadmium (LCC)
*   **Design Constraint:** The system relies on the inverse relationship between $T$ and $\alpha$ to maintain the Proliferation Resistance Index ($\Pi > 0.3$).

---

## 2. 🛡️ Proliferation Resistance & Safety Metrics

The repository includes scripts to calculate the **Intrinsic Co-recovery Index ($\Pi$)** based on the INPRO methodology:

$$
\Pi = \frac{1}{1 + \alpha_{U/Pu}}
$$

### Key Modules
*   **`thermo_safety.py`**: Calculates $\alpha$ and $\Pi$ across the full temperature range. Generates the "Safeguards Envelope" heatmaps.
*   **`viscosity_barrier.py`**: Models the kinematic viscosity of the salt to demonstrate passive safety against low-temperature misuse (freezing/stall).
*   **`cascading_misuse.py`**: Simulates iterative batch reprocessing to determine the number of stages required to reach weapons-grade purity (Red Team analysis).

---

## 3. ☢️ Radiation Transport & Shielding

Validation data from **MCNP 6.2** and **SCALE 6.2.3** is processed here to verify shielding and burnup criteria.

*   **Source Term:** LEU20 Silicide fuel (Burnup: 71–103 GWd/MTU).
*   **Shielding:** 15 cm Lead (Pb) attenuation profile.
*   **Dose Targets:** Reduction from 1,600 µSv/h (contact) to < 1 µSv/h (surface).

---

## 📂 Repository Structure

```text
├── data/
│   ├── mcnp_logs/          # Raw dose rate logs and criticality (k-eff) outputs
│   ├── scale_depletion/    # ORIGEN isotopic vectors (U/Pu/MA composition)
│   └── thermo_db/          # Gibbs free energy and activity coefficient tables
├── scripts/
│   ├── plotting/           # Python scripts generating the paper's figures
│   ├── kinetics/           # Batch dissolution/recovery ODE solvers
│   └── safeguards/         # Misuse vector simulations (Cascading, Thermal Shift)
├── docs/
│   ├── equations.tex       # LaTeX snippets for the mathematical framework
│   └── validation_report/  # Summary of V&V against experimental correlations
└── README.md
```

## 🚀 Usage

To generate the thermodynamic validation plots (Figure 3 in the manuscript):

```bash
python scripts/plotting/plot_thermo_safeguards.py --temp_min 650 --temp_max 900
```

To run the cascading misuse simulation:

```bash
python scripts/safeguards/simulate_cascade.py --stages 15 --alpha 1.0
```

---

## 📜 Citation

If utilizing this framework, please cite the associated conference paper/article:

> **Mahomane, R.R.M. *Conceptual Process Design and Safety Validation of a Modular Electro-Chemical Separator (MECS) for Actinide Recovery from MTR-Irradiated Materials.* .
```
