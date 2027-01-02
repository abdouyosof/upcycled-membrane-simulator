# Upcycled Membrane Performance Simulator

An interactive, browser-based simulation tool built to evaluate the technical viability of chemically upcycling end-of-life reverse osmosis (RO) desalination membranes into ultrafiltration (UF) membranes for textile wastewater treatment.

**Live Demo:** [abdouyosof.github.io](https://abdouyosof.github.io/)  
**Author:** Abdalla Yusuf — Chemical Engineering Graduate (Üsküdar University, 2026)  
**Portfolio:** [abdallayusuf.com](https://abdallayusuf.com)

---

## Overview

Over 840,000 RO membrane modules (~14,000 metric tons) are discarded globally each year. This simulator translates the computational framework from my B.Sc. graduation thesis into a transparent, accessible web interface—allowing engineers and researchers to stress-test operating trade-offs before running physical lab trials.

Instead of treating membrane performance as a black box or evaluating a single metric in isolation, the tool links **five coupled first-principles models** across transmembrane pressure, hydraulic resistance, solute rejection, concentration polarization, and time-dependent fouling.

---

## The 5 Coupled Models

1. **Darcy’s Law (Clean Water Flux):** Calculates pure water flux as a function of transmembrane pressure ($\Delta P$), dynamic viscosity ($\mu$), and intrinsic membrane resistance ($R_m$).
2. **Resistance-in-Series:** Partitions total hydraulic resistance into intrinsic membrane resistance, pore-blocking resistance, and cake-layer resistance to quantify flux decline:
   $$J = \frac{\Delta P}{\mu (R_m + R_p + R_c)}$$
3. **Solute (Dye) Rejection:** Estimates contaminant removal efficiency across operating conditions based on effective rejection coefficients.
4. **Concentration Polarization (Film Theory):** Models solute accumulation near the membrane surface as flux rises, capturing the boundary-layer modulus ($C_m / C_b$) driving surface fouling risk.
5. **Fouling Dynamics:** Tracks time-dependent fouling resistance and long-term flux decay over extended filtration runs.

---

## Baseline Reference Scenario

Under literature-informed reference conditions ($\Delta P = 3\text{ bar}$), the underlying MATLAB thesis suite exhibits:
* **Clean Water Flux:** $72.0\text{ LMH}$
* **Flux Decline (180 min):** Drops $55.0\%$ to $32.4\text{ LMH}$ due to fouling buildup
* **Dye Rejection:** $92.0\%$
* **Concentration Polarization Modulus:** $1.74$ at $72\text{ LMH}$
* **Long-Term Fouling Resistance:** $\approx 2.8 \times 10^{12}\text{ m}^{-1}$

---

## Validation & Scope Boundaries

* **Literature-Parameterized Simulations:** Outputs are derived from mechanistic physical equations and literature-informed parameters—not physical pilot-plant data.
* **Physical Consistency Verified:** The model suite was checked for monotonic physical behavior (linear flux scaling with pressure on clean membranes, flux decay as resistance accumulates, and rising polarization with flux) and passed department review at Üsküdar University.
* **Experimental Validation Required:** Independent laboratory testing on actual chemically upcycled RO modules and real textile effluent is still required before industrial scale-up.

---

## Getting Started

### Run Online
Visit the live simulator directly via GitHub Pages: **[https://abdouyosof.github.io/](https://abdouyosof.github.io/)**

### Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/abdouyosof/abdouyosof.github.io.git
   ```
2. Open the folder and launch `index.html` in any modern web browser (no build step or external server required).

---

## Repository Structure

```text
├── index.html          # Main simulator interface and styling/logic
├── README.md           # Project documentation
```

---

## License & Citation

This project is shared for educational, research, and portfolio demonstration purposes. If you reference the modeling framework or thesis context, please credit **Abdalla Yusuf** ([abdallayusuf.com](https://abdallayusuf.com)).