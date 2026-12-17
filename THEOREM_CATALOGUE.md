# Mathematical Results Catalogue

Jason Duran Dutton

Scientific Engineering and Field Integration (SEFI)

Initial catalogue — 17 December 2026

This catalogue indexes documented mathematical results, exact identities and conditional reconstruction arguments across the research programme.

Entries retain their original model assumptions. They are not assertions of a universal physical theory or claims of priority over published mathematics.

[Research programme](RESEARCH_PROGRAMME.md) | [Evidence register](EVIDENCE_REGISTER.md) | [Publication register](PUBLICATION_REGISTER.md)

## Stability and dynamical systems

[Frozen mathematical source and verification files](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/emergent_consciousness/math)

### ST-001 — Exact robust stability threshold

**Result:** Uniform exponential stability iff 0 <= epsilon < 7/145.

**Scope:** Specified two-matrix family with entrywise uncertainty and arbitrary switching.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/emergent_consciousness/math/verify_exact_threshold_theorem.py).

### ST-002 — Boundary metric interval

**Result:** Exact closed algebraic interval for admissible trace-one boundary metrics.

**Scope:** Specified common quadratic metric family.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/emergent_consciousness/math/verify_checkpoint_041_exact_interval.py).

### ST-003 — Boundary metric completeness

**Result:** All positive-definite common quadratic boundary metrics are classified up to positive scaling.

**Scope:** Common quadratic metrics only.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/emergent_consciousness/math/verify_checkpoint_042_metric_completeness.py).

## Geometric and Hamiltonian foundations

[Frozen mathematical source and verification files](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/foundational_audit/CP098)

### GW-001 — Canonical Gram realizability

**Result:** G is congruent to diag(-1,K,N,N*S). Minkowski realizability is equivalent to gamma >= 0, d >= 0 and gamma*d-b^2 = 0.

**Scope:** Regular audited sector on a four-dimensional Minkowski background.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/foundational_audit/CP098/CHECKPOINT_R29FB_2026-12-01.md).

### GW-002 — Moving-frame reconstruction

**Result:** Initial Gram agreement persists under the moving-frame ODE when D vanishes throughout the interval.

**Scope:** Conditional on persistent compatibility.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/foundational_audit/CP098/CHECKPOINT_R29FB_2026-12-01.md).

### GW-003 — Canonical correspondence

**Result:** Adapted-frame equations agree with the audited reduced equations.

**Scope:** Specified canonical Hamiltonian and regular proper-time sector.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/foundational_audit/CP098/CHECKPOINT_R29FB_2026-12-01.md).

### GW-004 — Constraint preservation

**Result:** pA'=Qcompat; g''=4*K*sigma*Qcompat; B'=D+4*K*sigma*Qcompat.

**Scope:** Corrected FA_FULL implementation.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/foundational_audit/CP098/CHECKPOINT_R29FB_2026-12-01.md).

### GW-005 — Conditional canonical lift

**Result:** Compatible reduced trajectories admit a conditional canonical reconstruction.

**Scope:** Initial realizability and persistent Qcompat=D=0; existence not established.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/foundational_audit/CP098/CHECKPOINT_R29FB_2026-12-01.md).

## Quantum information and recovery

[Frozen mathematical source and verification files](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery)

### QR-001 — Optimal qubit recovery

**Result:** Optimal logical CPTP entanglement fidelity is (1+|z|)/2.

**Scope:** Two-dimensional residual Gram channel.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/README.md).

### QR-002 — Closed-cycle coherence invariants

**Result:** Closed-cycle Gram products are invariant under diagonal phase gauge transformations.

**Scope:** Residual-state correlation matrices.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/README.md).

### QR-003 — Symmetric qutrit recovery

**Result:** F_opt=(1+2*r*cos(Phi/3))/3.

**Scope:** Admissible equal-magnitude qutrit correlations; principal cycle phase.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/README.md).

### QR-004 — Spectral recovery bound

**Result:** F_opt <= lambda_max(Gamma)/d.

**Scope:** Logical-only CPTP recovery of a Schur channel.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/README.md).

### QR-005 — Circulant saturation

**Result:** Circulant correlation matrices attain the spectral recovery bound.

**Scope:** Circulant Schur channels.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/README.md).

### QR-006 — Semidefinite recovery characterization

**Result:** F_opt=d^(-2)*max Tr(Gamma*C), with C positive semidefinite and diag(C)=1.

**Scope:** Logical-only recovery; related to established coherence optimization.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/README.md).

### QR-007 — Parametric recovery separation

**Result:** F_CPTP=1/4+t/8; F_CPTP-F_unitary > t/1600.

**Scope:** Constructed four-dimensional family; 0<t<=1.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/README.md).

### QR-008 — Reversal-conjugation symmetry

**Result:** The specified reversal-conjugation symmetry guarantees existence of an optimal diagonal unitary recovery.

**Scope:** Dimension four; Gamma = R*conj(Gamma)*R, where R exchanges two disjoint index pairs. Sufficient, not necessary.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/portable/verify_symmetry.py).

### QR-009 — Constructive momentum synthesis

**Result:** A positive 64-outcome momentum distribution realizes the target channel.

**Scope:** Specified asymmetric oscillator labels and engineered disturbance distribution.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/portable/verify_exact.py).

### QR-010 — Certified nonunitary advantage

**Result:** F_CPTP=9/32; F_unitary<1799/6400; gap>1/6400.

**Scope:** Constructed oscillator-mediated channel; explicit two-Kraus logical recovery.

**Evidence:** [Primary reference](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/portable/verify_exact.py).

## Review and publication status

This is a research navigation catalogue, not a substitute for complete mathematical proofs.

Formal academic review and literature positioning are separate from computational verification.

The two December quantum information manuscripts remain private for faculty consultation.

No institutional endorsement, journal acceptance or experimental validation is implied.

[Return to research overview](README.md)
