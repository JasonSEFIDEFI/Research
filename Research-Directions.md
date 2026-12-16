# Research Directions

## Quantum information research priority — December 16, 2026

The [technical oscillator-mediated recovery study](QUANTUM-RECOVERY.md) and [geometry-aware QEC perspective](Geometric-QEC/README.md) define an independent applied mathematical direction. Extend the symmetry analysis and investigate realistic noise and resource-matched recovery; practical advantages are open questions. The proposed co-design workflow integrates encoding, disturbance, recovery and hardware constraints without assuming the original field hypotheses.

## Current mathematical priority — December 2, 2026

The current question is whether the audited constrained worldline Hamiltonian admits persistent compatible trajectories with realizable geometry. Follow [SEFI-PY's mathematical roadmap](https://github.com/JasonSEFIDEFI/SEFI-PY) and the [December 1 public milestone](https://github.com/JasonSEFIDEFI/SEFI-PY/blob/0f573a96e0842ef78ec21064ded28ec2c9f3242f/research/foundational_audit/CP098/CHECKPOINT_R29FB_2026-12-01.md).

Priorities are to complete boundary and exceptional-case classification, distinguish branch containment from exhaustion, and establish a rigorous persistent-existence or nonexistence result. The December 2 roadmap reports local developments through R29FQ and FR work in progress; the later development record awaits consolidated publication and isolated reproduction. Formal proof review and the stabilization upper bound remain open.

The model assumes a Minkowski background. Physical emergence and particle identification are separate unresolved questions. Earlier localized-field, correlation, and applied software studies below retain their own assumptions and evidence.

## Separate field-model track: localized excitations and effective geometry

The [23 September 2026 checkpoint](10_DISSERTATION/research_direction_2026_09_23/research_direction_2026_09_23.md) records finite-domain traveling vortex rings, continuous global Noether charge, limited perturbation tests, two preliminary non-axisymmetric probes, and a low-energy phase-sector effective metric. It also records a Derrick-type obstruction under specified rest-state assumptions and unsuccessful alternative rest-loop searches.

Priority work is continuum and domain convergence, existence and nonexistence analysis, conserved quantities, spectral analysis across azimuthal sectors, nonlinear three-dimensional evolution, dimensional calibration, and comparison of characteristic geometries across sectors. Finite-grid residuals and finite-duration persistence establish neither continuum existence nor general stability.

## Displacement-engineered warp geometry

The September 29, 2026 manuscript is *Displacement-Engineered Warp Fields: Stability Surfaces and Worldline Geometry*. Its proposed objects are

$$
D:\mathbb R^4\times\mathbb R^n\to\mathbb R^4,\qquad
C(D,\nabla D,\nabla^2D,I^a)=0,
$$

$$
\mathcal E(D)=\{x\mid C=0\},\qquad
\Omega_D=\nabla\times D,\qquad
\dot\gamma=D(\gamma),\qquad
\dot I^a=f(D).
$$

The manuscript reports numerical envelope surfaces, a radial residual, vortex structure, and guided worldline deformation. The spatial curl and suppressed identity-space argument require explicit implementation conventions. The envelope is a candidate constraint set, not an established stable region.

Next work must specify an action or governing equations, explicit and dimensionally consistent $C$ and $f$, boundary conditions, numerical convergence, and perturbative stability. Physical interpretations additionally require derived characteristic geometry, stress-energy, causality, and comparison with relativistic dynamics. Figure-caption and prose inconsistencies are documented in [Warp-Field Geometry](Warp-Field-Geometry.md).

## Photonic quantum error correction

Current applied work includes the [coherent saddle encoding manuscript and numerical checks](https://github.com/JasonSEFIDEFI/SEFI-Manuscripts), the [photonic encoding/recovery workbench](https://github.com/JasonSEFIDEFI/SEFI_QEC_Stack/tree/research/photonic-workbench), and the separate [standard quantum benchmark package](https://github.com/JasonSEFIDEFI/SEFI_QEC_Stack/tree/feat/quantum-benchmark-v1/benchmark_pipeline). Exact common-displacement recovery is consistent with established subsystem protection; matched flat controls do not establish a curvature advantage.

Next work must use specified noise and decoding channels, unconditional state/entanglement metrics, matched controls, convergence checks, and hardware-aware calibration where physical claims are intended. Neither the earlier identity-bit prototype nor the foundational Hamiltonian results establish hardware QEC performance.

## Systems modeling

Investigate invariant manifolds, coupled state spaces, displacement and restoration maps, and geometric error measures in distributed dynamical systems. Every transfer requires domain-specific equations, assumptions, and baseline comparisons; geometry alone does not establish applicability.

## DNA handoff

Helical worldline and Frenet–Serret descriptions remain a specialist biophysics handoff. Biological interpretation, molecular modeling, and empirical validation are delegated; DNA geometry is not required to validate the central field theory.

## Evidence and reproducibility standard

Distinguish assumptions, analytical derivations, numerical observations, conjectures, failed searches, and experimental validation. Retain existing equations, profiles, residuals, perturbation histories, negative results, manuscripts, code, and submission records. Model changes require versioned derivations and suitable regression and convergence checks.

No present result establishes observed matter, spin or quantum statistics, electromagnetic identification of model charge, universal coupling, Einstein gravity, physical warp propulsion, continuum existence, or general stability. Quantization, common effective geometry, and gravitational dynamics remain separate longer-term research problems.

See [Collaboration and Handoff](Collaboration-and-Handoff.md) for prospective targets and division of responsibility.

## Geometric inverse reconstruction gate

[SEFI-INV-001](research/checkpoints/SEFI-INV-001.md) asks whether internal geometry can be inferred from observable dynamical response without prescribing it in advance. The four-stage protocol proceeds through conventional baseline, inverse reconstruction, framework comparison and scientific handoff review. Status: **Exploratory / Not Promoted**; formal promotion requires Jason Duran Dutton's explicit approval. This methodological route preserves the existing research priorities and evidence records.
