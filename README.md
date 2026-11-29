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

## Ecosystem

Part of the RGS–PSU–PRISM–Q6 research ecosystem:

- [theorem](https://github.com/fabianleonaressi95/theorem) — theorem register, proofs and audits
- [theroem](https://github.com/fabianleonaressi95/theroem) — mathematical library and manuscripts
- [rgs-qlg-quaternion-bridge](https://github.com/fabianleonaressi95/rgs-qlg-quaternion-bridge) — geometric/algebraic core (Q6, PRISM)
- [biverse](https://github.com/fabianleonaressi95/biverse) — PSU/Anti-Twin programme archive
- [ASTRAQ](https://github.com/fabianleonaressi95/ASTRAQ) — scaling-law analysis framework and app
- [astra-q-core](https://github.com/fabianleonaressi95/astra-q-core) — ASTRA-Q core modules
- [kilaw](https://github.com/fabianleonaressi95/kilaw) — computational research notebooks
- [naressi-zuliani-law-quantum-morphodynamics](https://github.com/fabianleonaressi95/naressi-zuliani-law-quantum-morphodynamics) — quantum morphodynamics demonstrations
- [q-proof](https://github.com/fabianleonaressi95/q-proof) — Q-Proof simulations (Apache-2.0)
- [cosmodex](https://github.com/fabianleonaressi95/cosmodex) / [cosmodex-pwa](https://github.com/fabianleonaressi95/cosmodex-pwa) — applications
