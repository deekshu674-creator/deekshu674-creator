# M Sai Deekshit

**Aeronautical Engineering Student · Computational Aerodynamics, Flight Mechanics & Reduced-Order Modeling**

Developing computational tools and numerical frameworks for aerospace engineering, with interests spanning aerodynamic optimisation, CFD, flight mechanics, aircraft design and multidisciplinary engineering analysis.

[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--6354--6872-A6CE39.svg)](https://orcid.org/0009-0009-6354-6872)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-m--sai--deekshit-0A66C2.svg)](https://www.linkedin.com/in/m-sai-deekshit-b190533)
[![Email](https://img.shields.io/badge/Email-deekshu674%40gmail.com-444444.svg)](mailto:deekshu674@gmail.com)

---

## Research Interests

- **Computational Aerodynamics & CFD** — Transonic small-perturbation PDEs, viscous laminar/RANS airfoil flows, vortex-panel and BEMT methods.
- **Reduced-Order Modeling & Numerical Optimization** — Weighted POD, shock-registered Shifted-POD (sPOD), QDEIM hyper-reduction, trust-region optimization, and Craig–Bampton CMS.
- **Flight Mechanics, Stability & Control** — Relaxed static stability, Polhamus vortex lift, 6-DOF state-space eigenmodes, LQR/SAS fly-by-wire synthesis, and MIL-STD-1797A flying qualities.
- **Electric Aircraft & Multidisciplinary Design (MDO)** — POH-calibrated electric propulsion, fixed-pitch propeller similarity, eVTOL Lift+Cruise sizing, battery electro-thermal dynamics, and RBDO/UQ.

---

## Featured Engineering Software

| Repository | Engineering Problem | Core Computational Methodology | Primary Language | Verification Status |
| :--- | :--- | :--- | :---: | :--- |
| **[Transonic-ROM-Airfoil-Optimization](https://github.com/deekshu674-creator/Transonic-ROM-Airfoil-Optimization)** | Shock-bearing transonic flow & wave-drag optimization | Conservative Murman–Cole TSP PDE (sparse Newton), $W$-POD, Shifted-POD, QDEIM (`65` sensors), TRPOD | Python | `5/5 pytest` · Level A–C |
| **[Multi-Propeller-Aerodynamics](https://github.com/deekshu674-creator/Multi-Propeller-Aerodynamics)** | Rotor-to-rotor wake interference in eVTOL/DEP arrays | 2D $(N_\psi \times N_r)$ BEMT, elliptic-integral Biot–Savart skewed vortex-ring wake, secant-trimmed Picard coupling | Python | `5/5 pytest` · Level A–D (vs. Leishman & Syal 2008) |
| **[Pipistrel-Velis-Electro-Analysis](https://github.com/deekshu674-creator/Pipistrel-Velis-Electro-Analysis)** | Electric trainer performance & battery SOH mission limits | Compressible ISA/CAS/TAS kinetics, 3-flap/windmilling polars, $P\propto\rho n^3$ RPM ceiling, NACA Rep. 640 $V_x/V_y$ | Python | `22/22 pytest` · Level A–D (published POH tables) |
| **[F35A-Flight-Dynamics](https://github.com/deekshu674-creator/F35A-Flight-Dynamics)** | Relaxed-static-stability dynamics & FBW stabilization | Open-literature F-35A vs. F-22A derivatives, Polhamus vortex lift, 6-DOF state-space, LQR + $n_z$ FBW & SAS | MATLAB + Python | `4/4 MATLAB` & `5/5 pytest` · Level A–C |
| **[FALCON-Aircraft-Conceptual-Design](https://github.com/deekshu674-creator/FALCON-Aircraft-Conceptual-Design)** | Automated conceptual sizing under epistemic uncertainty | Kahn-DAG MDF orchestrator (turbofan/turboprop/UAV), SLSQP MDO, SORA RBDO, Saltelli–Sobol & Hermite PCE | Python | `4/4 pytest` · Level A–C |
| **[Composite-Structural-ROM](https://github.com/deekshu674-creator/Composite-Structural-ROM)** | Fast transient dynamics of anisotropic CFRP structures | CLT/FSDT $[A,B,D,A_s]$, coupled bend–twist FEM ($D_{16}$), Newmark-$\beta$, Snapshot POD-Galerkin, Craig–Bampton CMS | Python | `4/4 pytest` · Level A–C |

### Complete Engineering Software Catalogue

| Repository | Domain | Language | Notes |
| :--- | :--- | :---: | :--- |
| **[eVTOL-Conceptual-Design](https://github.com/deekshu674-creator/eVTOL-Conceptual-Design)** | Urban Air Mobility Sizing | Python | 200-panel Hess–Smith solver, Class-II Lift+Cruise sizing, 800 V pack electro-thermal ODE (`7/7 pytest`) |
| **[Airfoil-CFD-Solver](https://github.com/deekshu674-creator/Airfoil-CFD-Solver)** | Incompressible CFD | Python (`Numba`) | Finite-difference verification, Red–Black SOR, and converged Rhie–Chow artificial-compressibility NACA 0012 (`Re=100`) |
| **[Supersonic-Wing-Optimization-Supplements](https://github.com/deekshu674-creator/Supersonic-Wing-Optimization-Supplements)** | Supersonic Aerodynamics | Python / Data | Camber reconstruction scripts & 19 open tabular supplemental Excel datasets (excludes third-party `OPSGER` FORTRAN) |
| **[LEO-Satellite-Terrestrial-Traffic-Steering](https://github.com/deekshu674-creator/LEO-Satellite-Terrestrial-Traffic-Steering)** | Space Communications / NTN | MATLAB | Zero-toolbox Ka-band LEO + terrestrial link budget & predictive MPC handover (`MATLAB R2026a` smoke/unit tests pass) |

---

## Technical Capabilities

- **Scientific Computing & Solvers:** Python (`NumPy`, `SciPy`, `Matplotlib`, `Pandas`, `Numba`, `pytest`), MATLAB (`R2026a`), Git / GitHub Actions.
- **Aerospace Analysis Tools (Applied / Coursework & Research):** ANSYS Fluent, NASA Aviary, legacy FORTRAN 77 panel-code post-processing.
- **Academic Attribution & Reproducibility:** Every repository includes valid `CITATION.cff` (CFF 1.2.0), `.zenodo.json` release-archiving metadata, `AUTHORS.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, and an OSI MIT License.

---

## Research & Academic Background

- **B.E. Aeronautical Engineering** — MVJ College of Engineering, Bengaluru (VTU), expected August 2027.
- **Research Mentorship:**
  - *Aerodynamic Optimization & Flow-Separation Control* — guided by **Prof. S. C. Gupta** (MVJCE).
  - *Electric Aircraft Flight Mechanics (Pipistrel Velis Electro)* — guided by **Prof. K. Sudhakar** (Retd., IIT Bombay) and **Rajkanwar Jolly** (Retd., CSIR–NAL).
- **Conference Presentations & Manuscripts:**
  - M. Sai Deekshit *et al.*, *"Proper Orthogonal Decomposition for Transonic Flow and Aerodynamic Optimization"* (Conference Presentation, 2025).
  - M. Sai Deekshit *et al.*, *"Electric Vertical Take-Off and Landing Aircraft for Urban Air Mobility"* (Conference Presentation, 2025).
  - M. Sai Deekshit, S. Kalyan Yadav, & Mayank Chaturvedi, *"A Mid-Fidelity MATLAB Framework for Multi-Propeller Aerodynamic Interference Analysis in eVTOL Conceptual Design"* (Conference Presentation, 2025).
  - M. Sai Deekshit, S. Kalyan Yadav, & Mayank Chaturvedi, *"FALCON: Framework for Aerospace Layout, Conceptualization, and Optimization Networks"* (Synergy Conference, 2026).
  - *Work in Progress:* Extended manuscripts on composite structural ROM, multi-constraint supersonic wing optimization, and transonic sPOD/QDEIM/TRPOD. *(No manuscript PDFs or unverified DOIs are posted prior to publication.)*

---

## Contact

- **ORCID:** [https://orcid.org/0009-0009-6354-6872](https://orcid.org/0009-0009-6354-6872)
- **LinkedIn:** [linkedin.com/in/m-sai-deekshit-b190533](https://www.linkedin.com/in/m-sai-deekshit-b190533)
- **Email:** `deekshu674@gmail.com`
- **Location:** Bengaluru, Karnataka, India
