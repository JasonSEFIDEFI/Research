# Geometry-dependent quantum recovery

**Symmetry constraints and nonunitary advantage**  
Jason Duran Dutton · December 14, 2026 technical working draft for academic review

Can a reversible logical operation always recover as much quantum coherence as a general trace-preserving operation? This study answers that question for specified channels produced by conditional oscillator dynamics, rather than assuming that a geometry is inherently protective.

<p align="center"><img src="assets/geometry-aware-qec/qec-displacement-surfaces.webp" alt="Dimensionless displacement surfaces and four asymmetric force labels" width="820"></p>


*Model-based displacement surfaces from the December 2026 perspective. The saddle is a coordinate description of prescribed displacements, not an independently derived physical field.*

## The model and the two results

A four-level logical register couples to two forced harmonic oscillators. Controlled encoding, a common unknown momentum kick, and inverse encoding induce a logical dephasing channel described by a correlation matrix. The recovery acts only on the logical register, with no access to the disturbance outcome or discarded oscillators.

1. **Symmetric encoding:** reversal-conjugation symmetry of the four-dimensional correlation matrix is sufficient for an optimal diagonal unitary recovery. Rectangular force labels satisfy the condition for arbitrary distributions of common momentum kicks. It is a sufficient condition, not a necessary condition.
2. **Asymmetric encoding:** four specified asymmetric labels and a constructed 64-outcome momentum distribution realize an example in which an explicit two-Kraus recovery outperforms every unitary recovery on the same logical channel.

<p align="center"><img src="assets/geometry-aware-qec/qec-certified-comparison.webp" alt="Exact fidelity optimum 9/32 and strict unitary upper bound 1799/6400" width="770"></p>


The optimal general recovery entanglement fidelity is **9/32 = 0.28125**. Every logical unitary achieves strictly less than **1799/6400 = 0.28109375**. The certified gap exceeds **1/6400**. The upper bound is not the achieved unitary optimum. Absolute fidelity is low, near the complete-dephasing value of 1/4; the study is not evidence of a practical high-fidelity memory.

<p align="center"><img src="https://raw.githubusercontent.com/JasonSEFIDEFI/SEFI-PY/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/figures/manuscript/FIG03_geometry_symmetry.png" alt="Geometry and symmetry" width="800"></p>

*Geometry and symmetry, from the frozen mathematical package.*

## Why investigate this now?

The result makes a bounded distinction between recovery classes. It shows why one should analyze the encoding and the disturbance together before choosing a recovery strategy. It does **not** establish that arbitrary asymmetry yields an advantage, that saddle curvature itself is protective, that the constructed distribution is realistic environmental noise, or that hardware resource overhead is reduced.

The manuscript explicitly relates its correlation-matrix optimization to established work on quantum coherence fraction, robustness and mixed-unitary Schur maps. Novelty and independent proof review remain to be assessed. Numerical oscillator evolution at cutoff 64 agrees with the analytical channel to a recorded maximum matrix-entry discrepancy of 4.91 × 10⁻¹⁵; this is numerical agreement, not a rigorous truncation bound.

## Reproduce this result

- [Frozen research evidence](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery)
- [Portable verification software](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/portable)
- [Mathematical figures and data](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/figures/manuscript)
- [Download frozen repository ZIP](https://github.com/JasonSEFIDEFI/SEFI-PY/archive/f437656f92f06d8948e1241a0b41bb075361ceab.zip)

Install Python 3.12 from https://www.python.org/downloads/. Extract the ZIP above, then open a terminal in research/quantum_recovery/portable inside the extracted repository.

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe verify_exact.py
.\.venv\Scripts\python.exe verify_channel.py
.\.venv\Scripts\python.exe verify_symmetry.py
.\.venv\Scripts\python.exe verify_oscillator.py
```

Linux/macOS:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python verify_exact.py
python verify_channel.py
python verify_symmetry.py
python verify_oscillator.py
```

Expect AQS-010A through AQS-010D PASS, 64 disturbance outcomes, two recovery Kraus operators and fidelity converging to 0.28125. The exact script checks the analytical certificate; the oscillator script checks numerical convergence, not a rigorous truncation bound. The original environment is documented in ENVIRONMENT.txt. Installation requires internet access. Linux execution was previously verified in an existing environment; fresh installations and Windows/macOS remain untested.

## Academic status and next question

The full December 14 technical manuscript is a private working draft for academic review; the public verification package above contains the supporting certificates and source. No journal acceptance, independent review or hardware validation is represented. The broader original SEFI hypotheses are not required for reproduction.

Next investigate less strongly dephasing noise, realistic photonic disturbances, implementation costs and access to auxiliary measurements. See [the system-design perspective](Geometric-QEC/README.md) for the separate engineering roadmap.

[Return to the programme](README.md) · [Figure rights](RIGHTS_AND_LICENSING.md) · [Publication register](PUBLICATION_REGISTER.md)
