# SEFI Research

**Scientific Engineering and Field Integration · Jason Duran Dutton**

How do geometry, dynamics, and constraints determine which structures can persist or carry information? This independent research programme moves from explicit mathematical assumptions to exact derivations, reproducible computations, and proposed experimental tests.

[Research programme](RESEARCH_PROGRAMME.md) · [Evidence and limitations](EVIDENCE_REGISTER.md) · [Publication register](PUBLICATION_REGISTER.md) · [Repository map](REPOSITORY_MAP.md)

## Current research — Geometry, Information, and the Limits of Quantum Noise Characterization

**What makes an interaction a source of quantum noise?** A disturbance that changes two phases together can leave their relative phase intact; a disturbance that changes their relationship can destroy encoded coherence. Understanding that distinction motivates the current investigation of field dynamics, observable noise and information protection.

The central objective is to develop a mathematical framework that determines what quantum noise information is necessary for recovery, how to obtain that information economically, and how to use it to achieve a specified computational reliability at minimum cost.

The current manuscript brings together mathematical analysis, computational investigation and a proposed experimental pathway. It asks which aspects of an environment must be characterized to choose a protection strategy, rather than assuming that every microscopic detail must be reconstructed. The manuscript is prepared for private academic review; independent proof review, originality assessment and laboratory validation remain open.

[Public geometric quantum noise research (QN001–QN100)](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/research/geometric-quantum-noise) · [Earlier exact recovery study](https://github.com/JasonSEFIDEFI/Research/blob/main/QUANTUM-RECOVERY.md)

## Earlier research milestone — Geometry-dependent quantum recovery

**Certified separation between mixed-unitary and general quantum operations**  
Submitted to *AVS Quantum Science*, December 20, 2026 — manuscript AQS26-AR-00298. Submission is not acceptance or peer review.

**Mathematical independence.** The geometry-dependent quantum recovery results are derived in standard quantum mechanics using explicitly specified oscillator dynamics, quantum channels and completely positive trace-preserving recovery maps. Their mathematical validity is independent of the original SEFI, GWFM and DEFI physical hypotheses. The recovery results can be evaluated on their own assumptions, derivations and reproducibility evidence; they neither require nor establish those hypotheses.

<details>
<summary><strong>▶ Open the narrated manuscript video player (3:34)</strong><br><img src="assets/video/geometry-dependent-quantum-recovery-preview.jpg" alt="Geometry-dependent quantum recovery — exact optimal general-recovery fidelity 17/32 and certified gap greater than 0.0023337" width="900"></summary>

https://github.com/user-attachments/assets/e73296ea-9f51-4a7f-a20d-60358bad0dcb

</details>

**[▶ Watch the narrated manuscript video (3:34)](https://github.com/user-attachments/assets/e73296ea-9f51-4a7f-a20d-60358bad0dcb)** · [1080p MP4 file](assets/video/geometry-dependent-quantum-recovery.mp4) · [Transcript](assets/video/geometry-dependent-quantum-recovery-transcript.md)

The study asks when a logical unitary is sufficient for optimal quantum recovery, and when a more general operation can do strictly better on the same channel.

| Certified result | Scope |
|---|---|
| **17/32 = 0.53125** | Exact optimal general-recovery entanglement fidelity for the constructed four-level channel. |
| **> 0.0023337** | Advantage over every logical unitary, hence every mixed-unitary recovery. |
| **> 0.5249 fidelity; > 0.00188 advantage** | Same fixed recovery, uniformly under specified independent Gaussian momentum broadening (0 ≤ σ ≤ 0.05), with ideal matched controls. |

**[Technical summary and reproduction instructions →](QUANTUM-RECOVERY.md)**  
[CP001–CP014 pinned code and certificates](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/997957cc7fcb11343eeec53a5ceb7ec433ad4892/research/quantum_recovery/cp001-cp014) · [Successful separate-machine automated replay](https://github.com/JasonSEFIDEFI/SEFI-PY/actions/runs/50299009797)

The mathematical comparison uses a prescribed conditional oscillator encoding and engineered disturbance law. It does **not** demonstrate high-fidelity quantum memory, measured environmental noise, practical fault tolerance, or reduced hardware overhead. Automated replay is not independent human proof review. The submitted full manuscript remains private; the summary and reproducibility package are public.

## Understand the broader research programme

<details>
<summary><strong>▶ Watch the original programme overview (2:45)</strong></summary>

<img src="https://raw.githubusercontent.com/JasonSEFIDEFI/Research/7fabcb8a8d0f19bc72d9fab54b762d2e25f99af4/assets/video/sefi-explainer-preview.jpg" alt="Geometry as a design principle for scalable quantum error correction — narrated programme overview" width="800">

https://github.com/user-attachments/assets/7d7676f5-c813-4e70-bbac-3b3862abb0c6

[Watch original overview](https://github.com/user-attachments/assets/7d7676f5-c813-4e70-bbac-3b3862abb0c6) · [1080p original file](https://github.com/JasonSEFIDEFI/Research/blob/675f12aa4424d387e153fddea8e73ac11100ae1e/assets/video/sefi_explainer_1080p30.mp4) · [Illustrated QEC perspective](Geometric-QEC/README.md)

</details>

**[Start with SEFI: The Big Picture — original geometric framework (PDF)](1.pdf)**

**From field geometry to physical identity.** What mathematical structures allow field modes to be distinguished, persist, and interact? The original SEFI (Single Entity Field Interpretation) investigates the electron as a field mode and the electron–positron relationship through geometric and conjugate-phase descriptions. GWFM explores worldline geometry, SEFI develops candidate identity and stability structures, and DEFI investigates their dynamical coupling.

The mathematical programme tests explicit models for invariant quantities, compatibility, persistence and obstructions. The microscopic interpretation remains an open hypothesis: the original worldline model assumes a spacetime background, and the classical field models do not derive the physical electron or positron. The quantum recovery results use standard quantum mechanics and do not depend on this hypothesis. [Explore the research origins and mathematical framework →](RESEARCH_PROGRAMME.md#the-original-hypothesis).

| Research direction | Where to begin |
|---|---|
| Quantum information and photonics | [Technical recovery study](QUANTUM-RECOVERY.md) · [Geometry-aware QEC perspective](Geometric-QEC/README.md) · [Standard QEC benchmark](https://github.com/JasonSEFIDEFI/SEFI_QEC_Stack/tree/feat/quantum-benchmark-v1/benchmark_pipeline) |
| Mathematical foundations and dynamics | [Mathematical results catalogue](THEOREM_CATALOGUE.md) · [SEFI-PY](https://github.com/JasonSEFIDEFI/SEFI-PY) · [Research status](RESEARCH_STATUS.md) |
| Field models and engineering prototypes | [Research directions](Research-Directions.md) · [SEFI Voxel](https://github.com/JasonSEFIDEFI/SEFI-Voxel) |
| Original manuscripts and research history | [Foundational manuscript archive](https://github.com/JasonSEFIDEFI/SEFI-Manuscripts) · [Illustrated author book](https://github.com/JasonSEFIDEFI/Publishing-V-Drive-Content) · [Previous detailed landing page](https://github.com/JasonSEFIDEFI/Research/blob/505db16c11e3eb6907e5e376066b787b6ce6d98d/README.md) |

## Research development roadmap

The long-term objective is to connect mathematical foundations, reproducible computation, experimental science and practical technology. The following roadmap describes proposed research directions, not institutional commitments.

```mermaid
flowchart TD
    A["Current research<br/>Mathematics and reproducible computation"] --> B["Independent academic review"]
    B --> C["Interdisciplinary collaboration"]
    C --> D["Foundational physics"]
    C --> E["Applied quantum information"]
    D --> F["Distinctive, testable physical predictions"]
    E --> G["Computational and engineering benchmarks"]
    F --> H["Controlled physical experiments"]
    G --> I["Controlled implementation tests"]
    H --> J["Independent assessment and replication"]
    I --> J
    J --> K["Refine, reject or extend models<br/>Publish findings"]
    C --> L["QIT education"]
    K --> L
    classDef current fill:#164e63,color:#fff,stroke:#0891b2
    classDef pathway fill:#243b53,color:#fff,stroke:#64748b
    classDef outcome fill:#334155,color:#fff,stroke:#94a3b8
    class A current
    class D,E pathway
    class K,L outcome
```

| Proposed stage | Intended outcome |
|---|---|
| Academic review | Independent examination of assumptions, proofs and reproducibility |
| Collaborative development | Faculty, researchers and students contributing complementary expertise |
| Predictive modeling | Measurable predictions and comparisons with established models |
| Experimental development | Feasible, calibrated tests with appropriate controls |
| Scientific assessment | Independent replication, model refinement or rejection, and publication |
| Educational development | Geometry-first quantum information technology education |

The two research pathways are complementary but scientifically distinct. Applied quantum information results do not require acceptance of the original physical interpretation. Experimental outcomes are not presumed: evidence may support, constrain or contradict a model.

Potential collaboration spans mathematical physics, quantum information, scientific software, artificial intelligence, experimental engineering and STEM education.

## Education initiative — QIT

**[QIT: Quantum Information Technology](https://github.com/JasonSEFIDEFI/QIT)** is a geometry-first curriculum-development initiative connecting quantum information science, IT, software engineering and reproducible research. The curriculum covers state-space geometry, operators, symmetry, invariants, noise models and quantum recovery.

[Educational philosophy](https://github.com/JasonSEFIDEFI/QIT/blob/main/docs/EDUCATIONAL_PHILOSOPHY.md) · [Proposed graduate curriculum](https://github.com/JasonSEFIDEFI/QIT/blob/main/curriculum/PROGRAM.md) · [Faculty collaboration proposal](https://github.com/JasonSEFIDEFI/QIT/blob/main/docs/FACULTY_PROPOSAL.md) · [Try the first lab](https://github.com/JasonSEFIDEFI/QIT/tree/main/labs/001-code-subspaces)

The project is an independent educational proposal; university approval and formal program adoption have not been obtained.

## Review, reproduce, or collaborate

I am an independent researcher pursuing a BSIT at American InterContinental University. I welcome independent mathematical review, reproduction, and collaboration, particularly on physically relevant noise models and recovery implementation.

- [Methodology and scientific standards](RESEARCH_METHODOLOGY.md)
- [Collaboration and handoff](Collaboration-and-Handoff.md)
- [Professional portfolio](https://github.com/JasonSEFIDEFI/CV-) · [Contact](mailto:sefidefi@outlook.com)

No peer-reviewed journal publication or acceptance is verified by the [publication register](PUBLICATION_REGISTER.md). The programme does not claim an awarded doctorate, university sponsorship, or experimental validation of the quantum recovery results.

_Last navigation review: December 28, 2026. [Rights and figure credits](RIGHTS_AND_LICENSING.md). Earlier materials remain accessible through their repositories and Git history._
