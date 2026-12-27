# M. Sai Deekshit

**Aeronautical Engineering Undergraduate · Computational Aerodynamics, Flight Mechanics & Reduced-Order Modeling**

Developing reproducible, open-source computational tools and numerical frameworks for aerospace engineering — spanning transonic and supersonic aerodynamics, multi-propeller wakes, flight dynamics & control, electric aircraft performance, and multidisciplinary design optimization (MDO).

[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--6354--6872-A6CE39.svg)](https://orcid.org/0009-0009-6354-6872)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-m--sai--deekshit-0A66C2.svg)](https://www.linkedin.com/in/m-sai-deekshit-b190533)
[![Email](https://img.shields.io/badge/Email-deekshu674%40gmail.com-444444.svg)](mailto:deekshu674@gmail.com)
[![Journal Paper](https://img.shields.io/badge/DOI-10.11648%2Fj.ajae.20261202.12-004488.svg)](https://doi.org/10.11648/j.ajae.20261202.12)

---

## Research Interests

- **Computational Aerodynamics & CFD** — Vortex-panel methods, transonic small-perturbation (TSP) PDEs, supersonic wing camber optimization, multi-propeller BEMT/wake interference, and incompressible laminar Navier–Stokes flows.
- **Reduced-Order Modeling & Optimization** — Proper Orthogonal Decomposition (POD), shock-registered Shifted-POD (sPOD), QDEIM hyper-reduction, trust-region optimization (TRPOD), SQP/SLSQP, Lagrange-multiplier methods, and Craig–Bampton CMS.
- **Flight Mechanics, Stability & Control** — Stability and control derivatives, relaxed static stability, Polhamus vortex lift, 6-DOF state-space eigenmodes, LQR/SAS fly-by-wire synthesis, and system identification.
- **Electric Aircraft & Conceptual Sizing (MDO/UQ)** — POH-calibrated electric propulsion, fixed-pitch propeller similarity, Lift+Cruise eVTOL sizing, battery electro-thermal ODEs, RBDO, and Monte Carlo / Sobol / PCE uncertainty quantification.

---

## Open-Source Engineering Software (MIT · Zenodo-Archived)

All 10 public repositories are standalone, MIT-licensed, and archived on Zenodo with verified **Concept DOIs** (`CITATION.cff` CFF 1.2.0 + `.zenodo.json`).

### Featured Repositories

| Repository | Engineering Problem | Core Methodology | Language | Verification | Concept DOI |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **[Transonic-ROM-Airfoil-Optimization](https://github.com/deekshu674-creator/Transonic-ROM-Airfoil-Optimization)** | Shock-bearing transonic flow & wave-drag optimization | Conservative 2D Murman–Cole TSP PDE (sparse Newton), $W$-POD, Shifted-POD, QDEIM (`65` sensors), TRPOD | Python | `5/5 pytest` · Verification vs. FOM | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559792.svg)](https://doi.org/10.5281/zenodo.25559792) |
| **[Multi-Propeller-Aerodynamics](https://github.com/deekshu674-creator/Multi-Propeller-Aerodynamics)** | Rotor-to-rotor wake interference in eVTOL/DEP arrays | 2D BEMT + elliptic-integral Biot–Savart skewed vortex-ring wake, Picard coupling | Python | `5/5 pytest` · Verification (vs. Leishman & Syal 2008) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559796.svg)](https://doi.org/10.5281/zenodo.25559796) |
| **[Pipistrel-Velis-Electro-Analysis](https://github.com/deekshu674-creator/Pipistrel-Velis-Electro-Analysis)** | Electric trainer performance & battery SOH mission limits | ISA/CAS/TAS kinetics, 3-flap/windmilling polars, $P\propto\rho n^3$ RPM ceiling, NACA Rep. 640 $V_x/V_y$ | Python | `22/22 pytest` · POH Calibration + Off-ISA check | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559806.svg)](https://doi.org/10.5281/zenodo.25559806) |
| **[F35A-Flight-Dynamics](https://github.com/deekshu674-creator/F35A-Flight-Dynamics)** | Open-data RSS flight dynamics & FBW stabilization | F-35A vs. F-22A Cat A–C estimates, Polhamus vortex lift, 6-DOF state-space, LQR + $n_z$ FBW & SAS | MATLAB + Python | `4/4 MATLAB` & `5/5 pytest` · Verification | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559812.svg)](https://doi.org/10.5281/zenodo.25559812) |
| **[FALCON-Aircraft-Conceptual-Design](https://github.com/deekshu674-creator/FALCON-Aircraft-Conceptual-Design)** | Automated conceptual sizing under uncertainty | Kahn-DAG MDF orchestrator, SLSQP MDO, SORA RBDO, Saltelli–Sobol & Hermite PCE | Python | `4/4 pytest` · Calibration + Verification | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559814.svg)](https://doi.org/10.5281/zenodo.25559814) |
| **[Composite-Structural-ROM](https://github.com/deekshu674-creator/Composite-Structural-ROM)** | Transient dynamics of anisotropic CFRP structures | CLT/FSDT laminates, coupled bend–twist FEM ($D_{16}$), Newmark-$\beta$, POD-Galerkin, Craig–Bampton CMS | Python | `4/4 pytest` · Verification vs. FOM | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559818.svg)](https://doi.org/10.5281/zenodo.25559818) |

### Additional Repositories

| Repository | Domain | Language | Summary | Concept DOI |
| :--- | :--- | :---: | :--- | :---: |
| **[eVTOL-Conceptual-Design](https://github.com/deekshu674-creator/eVTOL-Conceptual-Design)** | Urban Air Mobility | Python | 200-panel Hess–Smith solver, Class-II Lift+Cruise sizing, 800 V Li-ion electro-thermal ODE (`7/7 pytest`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559820.svg)](https://doi.org/10.5281/zenodo.25559820) |
| **[Airfoil-CFD-Solver](https://github.com/deekshu674-creator/Airfoil-CFD-Solver)** | Incompressible CFD | Python (`Numba`) | 2D laminar NACA 0012 solver with upwind advection & Rhie–Chow artificial compressibility (`Re = 100`) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559822.svg)](https://doi.org/10.5281/zenodo.25559822) |
| **[Supersonic-Wing-Optimization-Supplements](https://github.com/deekshu674-creator/Supersonic-Wing-Optimization-Supplements)** | Supersonic Aerodynamics | Python / Data | Camber-reconstruction scripts, 6-circle LE closure & 19 open Excel worksheets *(excludes legacy `OPSGER` Fortran)* | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559832.svg)](https://doi.org/10.5281/zenodo.25559832) |
| **[LEO-Satellite-Terrestrial-Traffic-Steering](https://github.com/deekshu674-creator/LEO-Satellite-Terrestrial-Traffic-Steering)** | Space Comms / NTN | MATLAB | Zero-toolbox Ka-band LEO + terrestrial link budget, queue dynamics & steering controller (`MATLAB R2026a` tests pass) | [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25559834.svg)](https://doi.org/10.5281/zenodo.25559834) |

*In ongoing private development:* **AEROSID-X** (offline Python FastAPI/Plotly workbench for 6-DOF simulation, system identification, and PID/LQR/INDI/SMC/MPC flight control).

---

## Publications & Manuscripts

### Peer-Reviewed Journal Article (Published)
1. **M. Sai Deekshit** and S. C. Gupta, *"Transonic Flow Past Wing Optimised for Supersonic Flow with Pitching Moment Constraint,"* *American Journal of Aerospace Engineering*, vol. 12, no. 2, pp. 40–52, 2026 (published online 27 Nov 2026). **DOI:** [`10.11648/j.ajae.20261202.12`](https://doi.org/10.11648/j.ajae.20261202.12)

### Conference Presentations
2. **M. Sai Deekshit**, S. Kalyan Yadav, and M. Chaturvedi, *"FALCON: Framework for Aerospace Layout, Conceptualization, and Optimization Networks,"* SYNERGY 2026 (IC-SIIT), M S Ramaiah University of Applied Sciences, Bengaluru, 15–17 July 2026 (Paper ID 122).
3. **M. Sai Deekshit**, S. Kalyan Yadav, and M. Chaturvedi, *"A Mid-Fidelity MATLAB Framework for Multi-Propeller Aerodynamic Interference Analysis in eVTOL Conceptual Design,"* SYNERGY 2026 (IC-SIIT), M S Ramaiah University of Applied Sciences, Bengaluru, 15–17 July 2026 (Paper ID 123).
4. S. Kalyan Yadav, **M. Sai Deekshit**, and M. Chaturvedi, *"Proper Orthogonal Decomposition for Transonic Flow and Aerodynamic Optimization,"* Conference Presentation, 2025.
5. S. Kalyan Yadav, **M. Sai Deekshit**, M. Chaturvedi, B. Hemanth, and J. Vikram, *"Electric Vertical Take-Off and Landing Aircraft for Urban Air Mobility: A Comprehensive, Validated Review of Design, Performance and System Integration,"* Conference Presentation, 2025.

### Manuscripts in Preparation
6. **M. Sai Deekshit**, M. Chaturvedi, Ayeesha M. S., and Anusree M., *"A Unified Orthogonal Decomposition Framework for Reduced-Order Modelling of Isotropic, Orthotropic and Anisotropic Composite Structural Systems."*
7. **M. Sai Deekshit** and S. C. Gupta, *"Estimation of Morphing Camber for Range and Endurance Performance for IC/Prop Driven Airplane."*
8. **M. Sai Deekshit** and S. C. Gupta, *"Multi-constraint Wing Optimisation at Supersonic Speeds."*

---

## Technical Skills

| Category | Tools & Methods |
| :--- | :--- |
| **Programming** | **MATLAB** (primary), **Python** (`NumPy`, `SciPy`, `pandas`, `Matplotlib`, `Numba`, `pytest`), **Fortran** (working use: running/adapting existing aero codes), **C/C++ & Simulink** (introductory), **Git** & **LaTeX** |
| **CAE & Simulation** | ANSYS Fluent, ANSYS Workbench, ANSYS APDL, OpenVSP, SimScale |
| **CAD (working familiarity)** | CATIA V5, SolidWorks, Autodesk Fusion 360 |
| **Core Methods** | Vortex-panel & TSP solvers, BEMT/wake modeling, 2D incompressible NS, 6-DOF stability & control, Raymer/Roskam sizing, SQP/SLSQP, Lagrange multipliers, POD/sPOD/QDEIM/Craig–Bampton ROM, Monte Carlo & Sobol/PCE UQ |

---

## Education, Mentorship & Honours

- **B.E. Aeronautical Engineering** — MVJ College of Engineering (MVJCE), Bengaluru (expected August 2027) · CGPA **8.05 / 10**
- **Research Mentorship:**
  - *Aerodynamic Optimisation & Flow-Separation Research* (2025–Present) — **Prof. S. C. Gupta**, MVJCE
  - *Flight Mechanics Research — Pipistrel Velis Electro* (2026–Present) — **Prof. K. Sudhakar** (Retd., IIT Bombay) & **Rajkanwar Jolly** (Retd., CSIR–NAL)
- **Positions & Honours:**
  - **NACDeC Team Member**, National Aeronautics Design Challenge (MVJCE)
  - **NASA Ames Space Settlement Design Contest** (2016–2018) — designs selected in 2017 & 2018; invited to present at International Space Conference 2017
  - **Gold Medals**, Aptitude Talent Search Olympiad & Mathematics Talent Search Olympiad
- **Certifications:** Python, C & C++ (IIT Bombay Spoken Tutorial) · SYNERGY 2026 (IC-SIIT) participation certificates (Paper IDs 122 & 123)

---

## Contact

- **ORCID:** [https://orcid.org/0009-0009-6354-6872](https://orcid.org/0009-0009-6354-6872)
- **LinkedIn:** [linkedin.com/in/m-sai-deekshit-b190533](https://www.linkedin.com/in/m-sai-deekshit-b190533)
- **Email:** `deekshu674@gmail.com`
- **Location:** Bengaluru, Karnataka, India
