# ASTRA-Q Core

Core computational modules for the ASTRA-Q framework: orbital/SSA
analysis, Koopman-EDMD and nonlinear scaling-law engines, kernel and
perturbation-expansion analyses.

Seeded from the [ASTRAQ](https://github.com/fabianleonaressi95/ASTRAQ)
repository, which hosts the full application, manuscript, and demos.

## Contents

- `astra_q_ssa.py` — SSA engine (TLE/CelesTrak ingestion, orbital propagation)
- `astraq_engine.py` — main engine module
- `engines/` — nonlinear response and dynamical engines
- `models/` — scaling-law and perturbation models
- `kernel_K2_analysis.py`, `perturbation_expansion.py`,
  `scaling_law_verification.py` — analysis scripts
- `universal_scaling_law_demo.py` — demo driver

## Requirements

See `requirements.txt` (Python 3.10+, numpy, scipy, pandas, sgp4,
streamlit-compatible stack).
