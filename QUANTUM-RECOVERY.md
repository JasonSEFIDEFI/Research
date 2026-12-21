# Geometry-dependent quantum recovery

**Certified separation between mixed-unitary and general quantum operations**  
Jason Duran Dutton · December 18, 2026 research release (CP001–CP014)  
Submitted to *AVS Quantum Science*, December 20, 2026 (AQS26-AR-00298; receipt confirmed, no acceptance claimed).

## Mathematical assumptions and independence

The recovery theorem, channel constructions, optimization and certificates are formulated within standard quantum mechanics and quantum information theory. The specified conditional oscillator encoding, momentum disturbance law and recovery objective are the model assumptions. No postulate from the original SEFI, GWFM or DEFI physical hypotheses is required for these derivations or for reproducing the computational results. The QEC work consequently stands as a separate mathematical investigation; it does not establish the original physical hypotheses.

<details>
<summary><strong>▶ Open the narrated manuscript video player (3:34)</strong><br><img src="assets/video/geometry-dependent-quantum-recovery-preview.jpg" alt="Geometry-dependent quantum recovery — narrated manuscript overview" width="900"></summary>

https://github.com/user-attachments/assets/e73296ea-9f51-4a7f-a20d-60358bad0dcb

</details>

**[▶ Watch the narrated manuscript overview](https://github.com/user-attachments/assets/e73296ea-9f51-4a7f-a20d-60358bad0dcb)** · [MP4 file](assets/video/geometry-dependent-quantum-recovery.mp4) · [Transcript](assets/video/geometry-dependent-quantum-recovery-transcript.md)

Can a reversible logical operation always recover as much quantum coherence as a general trace-preserving operation? This study answers that question for specified channels produced by conditional oscillator dynamics, rather than assuming that a geometry is inherently protective.

<p align="center"><img src="assets/geometry-aware-qec/cp014-neon-displacements.webp" alt="Dimensionless displacement surfaces and four asymmetric force labels" width="820"></p>


*Model-based displacement surfaces from the December 2026 perspective. The saddle is a coordinate description of prescribed displacements, not an independently derived physical field.*

## The model and original results

A four-level logical register couples to two forced harmonic oscillators. Controlled encoding, a common unknown momentum kick, and inverse encoding induce a logical dephasing channel described by a correlation matrix. The recovery acts only on the logical register, with no access to the disturbance outcome or discarded oscillators.

1. **Symmetric encoding:** reversal-conjugation symmetry of the four-dimensional correlation matrix is sufficient for an optimal diagonal unitary recovery. Rectangular force labels satisfy the condition for arbitrary distributions of common momentum kicks. It is a sufficient condition, not a necessary condition.
2. **Symmetric disturbance law:** If the correlation matrix is diagonally unitarily equivalent to a real correlation matrix and d ≤ 5, a logical unitary is optimal. In the four-level model, a single shifted Gaussian law cannot yield a strict separation. This is sufficient, not necessary.
3. **Asymmetric encoding:** four specified asymmetric labels and a constructed 64-outcome momentum distribution realize an example in which an explicit two-Kraus recovery outperforms every unitary recovery on the same logical channel.

<p align="center"><img src="assets/geometry-aware-qec/qec-certified-comparison.webp" alt="Exact fidelity optimum 9/32 and strict unitary upper bound 1799/6400" width="770"></p>


In the original baseline, the optimal general recovery entanglement fidelity is **9/32 = 0.28125**. Every logical unitary achieves strictly less than **1799/6400 = 0.28109375**. The certified gap exceeds **1/6400**. The upper bound is not the achieved unitary optimum. Absolute fidelity is low, near the complete-dephasing value of 1/4; the study is not evidence of a practical high-fidelity memory.

<p align="center"><img src="https://raw.githubusercontent.com/JasonSEFIDEFI/SEFI-PY/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/figures/manuscript/FIG03_geometry_symmetry.png" alt="Geometry and symmetry" width="800"></p>

*Geometry and symmetry, from the frozen mathematical package.*

## December 18: certified advantage at higher fidelity

The CP001–CP014 research cycle extends the original asymmetric example through exact optimization, continuous momentum laws, and a generalized rank-two recovery. The comparison is always between a trace-preserving logical recovery and every logical unitary acting on the same channel, using entanglement fidelity as the objective.

| Checkpoint | Result | Scope |
|---|---|---|
| CP003–CP004 | Optimal CPTP fidelity 0.4310933757; exact unitary optimum 0.4248064757 | Fixed correlation family and 8 × 8 kick grid |
| CP010–CP011 | 1.661023 < t_max < 1.661387; corresponding CPTP optimum between 0.457627875 and 0.457673375 | All probability distributions on the continuous momentum torus, within the fixed original correlation family |
| CP012–CP013 | **17/32 = 0.53125** optimal CPTP fidelity; unitary optimum bracketed between approximately 0.52888594 and 0.52891621 | New rational rank-two recovery and an exact 13-outcome continuous-momentum construction |
| CP014 | **Fixed-recovery fidelity > 0.5249 and advantage > 0.00188** | Uniformly for independent Gaussian momentum broadening with 0 ≤ σ ≤ 0.05, under ideal matched control |

<p align="center"><img src="assets/geometry-aware-qec/cp014-neon-channel.webp" alt="Thirteen exact CP012 probability-weighted phase-pair outcomes and correlation-matrix magnitudes" width="800"></p>

*The reconstructed channel uses exact complex entries; magnitudes are displayed to two decimals. The disturbance is engineered, not measured.*

<p align="center"><img src="assets/geometry-aware-qec/cp014-neon-certificates.webp" alt="Certified unbroadened recovery comparison and uniform broadening advantage" width="800"></p>

*Conservative outward-rounded phase-torus enclosure and interval-certified Gaussian-broadening bounds.*

For the generalized channel, the certified gap over every logical unitary exceeds **0.0023337**. CP012 establishes the exact CPTP optimum and excludes equality by a unitary; CP013 bounds the global unitary optimum; CP014 extends the comparison uniformly across a continuous range of broadening, not merely a finite set of sampled noise values.

The checks include symbolic primal–dual certificates, interval-arithmetic enclosures, and independent numerical oscillator implementations. CP005–CP008 additionally investigate control and disturbance perturbations in the original family. These are model-specific recovery results, not a proof of fault tolerance or experimental quantum memory performance. The CP012–CP014 channel has higher absolute fidelity than the initial example, but remains far from a high-fidelity logical memory.

[Read the full verification package](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/997957cc7fcb11343eeec53a5ceb7ec433ad4892/research/quantum_recovery/cp001-cp014) · [Successful independent GitHub Actions replay](https://github.com/JasonSEFIDEFI/SEFI-PY/actions/runs/50299009797)

## Why investigate this now?

The result makes a bounded distinction between recovery classes. It shows why one should analyze the encoding and the disturbance together before choosing a recovery strategy. It does **not** establish that arbitrary asymmetry yields an advantage, that saddle curvature itself is protective, that the constructed distribution is realistic environmental noise, or that hardware resource overhead is reduced.

The manuscript explicitly relates its correlation-matrix optimization to established work on quantum coherence fraction, robustness and mixed-unitary Schur maps. Novelty and independent proof review remain to be assessed. For CP014, independent finite-basis oscillator propagation at cutoff 64 per mode agrees with the analytical channel to about 2.24 × 10⁻¹⁴ maximum computed entrywise discrepancy at both broadening endpoints. This is numerical agreement, not a rigorous truncation bound.

## Reproduce the complete research release

The frozen release is commit [`997957c`](https://github.com/JasonSEFIDEFI/SEFI-PY/commit/997957cc7fcb11343eeec53a5ceb7ec433ad4892). It passed locally on the author's Linux laptop and on a separate GitHub-hosted Linux runner on December 18, 2026. The automated run completed 13 checkpoint directories (CP001–CP008 and CP010–CP014) plus the consolidated CP001–CP008 audit (CP009 stage); regenerated data and logs were uploaded as a workflow artifact.

```bash
git clone --branch research/aqs-quantum-recovery https://github.com/JasonSEFIDEFI/SEFI-PY.git
cd SEFI-PY
git checkout 997957cc7fcb11343eeec53a5ceb7ec433ad4892
cd research/quantum_recovery/cp001-cp014
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
bash run_all.sh
```

The scripts run in an isolated output directory and leave the committed reference results intact. Expect `PASS: COMPLETE CP001-CP014 REPRODUCTION`. Python 3.12 and the dependencies listed in the release are required. Linux has been verified; a native Windows or macOS replay of this full package has not yet been established. Windows users can use a Linux environment such as WSL for the Bash runner.

- [Pinned source, certificates, and reference data](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/997957cc7fcb11343eeec53a5ceb7ec433ad4892/research/quantum_recovery/cp001-cp014)
- [Workflow run and job log](https://github.com/JasonSEFIDEFI/SEFI-PY/actions/runs/50299009797)
- [Regenerated results artifact](https://github.com/JasonSEFIDEFI/SEFI-PY/actions/runs/50299009797/artifacts/17228625167) (GitHub retention applies)
- [Frozen repository ZIP](https://github.com/JasonSEFIDEFI/SEFI-PY/archive/997957cc7fcb11343eeec53a5ceb7ec433ad4892.zip)

A passing automated replay checks the supplied calculations and assertions; it is not an independent human proof audit, peer review, or hardware validation.

## Original baseline reproduction (historical)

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

## Academic status and collaboration

The technical manuscript was submitted to *AVS Quantum Science* on December 20, 2026 (AQS26-AR-00298; journal receipt confirmed). Its full text remains private. The separate perspective article remains a private working draft for academic review. The public verification package contains the supporting certificates and source. No journal acceptance, independent human review or hardware validation is represented. The broader original SEFI hypotheses are not required for reproduction.

I invite researchers and engineers to reproduce the results, challenge the proofs, and investigate how geometry-aware recovery can complement established quantum error-correcting codes. My long-term objective is practical fault-tolerant quantum error correction. The next research questions are realistic noise models, recovery implementation cost, repeated correction cycles, logical error suppression, and integration with established codes. Please report discrepancies or propose collaboration through [the project issues](https://github.com/JasonSEFIDEFI/SEFI-PY/issues). See [the system-design perspective](Geometric-QEC/README.md) for the separate engineering roadmap.

[Return to the programme](README.md) · [Figure rights](RIGHTS_AND_LICENSING.md) · [Publication register](PUBLICATION_REGISTER.md)
