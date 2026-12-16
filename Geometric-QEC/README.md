# Geometry as a Design Principle for Scalable Quantum Error Correction

*Anticipating the Next Computational Bottleneck*

Jason Duran Dutton · BSIT student, American InterContinental University  
December 2026 · Independent perspective draft for faculty consultation

<p align="center"><img src="../assets/geometry-aware-qec/qec-highlight.webp" alt="Geometry as a design principle for scalable quantum error correction" width="830"></p>


*Conceptual artwork from the article; not an experimental apparatus or demonstrated engineering advantage.*

## Building a quantum computer is not enough

More qubits do not automatically mean more useful computation. Error detection, decoding, measurement, communication and control consume resources. The question is how much reliable computation can be obtained from the resources available.

<p align="center"><img src="../assets/geometry-aware-qec/qec-bottleneck.webp" alt="Illustrative fault-tolerant quantum computing resource bottleneck" width="790"></p>


*Conceptual, architecture-dependent illustration: no universal hardware overhead or measured resource relationship is claimed.*

## Why geometry matters

The research investigates three complementary design choices: physical hardware arrangements, mathematical encoding relationships, and how encoded states evolve through disturbances. The goal is not to replace quantum error correction. It is to investigate whether avoidable correction requirements can be reduced through encoding and recovery co-design.

<p align="center"><img src="../assets/geometry-aware-qec/qec-geometry.webp" alt="Hardware, encoding and dynamical geometry" width="790"></p>


## From a mathematical result to an engineering question

The separate [technical study](../QUANTUM-RECOVERY.md) establishes a sufficient symmetry condition for optimal unitary recovery in a specified four-dimensional logical channel. An asymmetric construction produces an explicit two-Kraus recovery with fidelity 9/32, above every logical unitary's strict upper bound of 1799/6400. It compares recovery classes for the same channel, not competing physical encoders. The achieved fidelity is low, and practical resource savings have not been demonstrated.

<p align="center"><img src="../assets/geometry-aware-qec/qec-certified-comparison.webp" alt="Exact optimum and strict upper bound for general versus unitary recovery" width="790"></p>


*Exact model comparison; the unitary upper bound is not an attained optimum.*

## Research roadmap

<p align="center"><img src="../assets/geometry-aware-qec/qec-codesign.webp" alt="Proposed geometry-aware system co-design workflow" width="790"></p>


*Proposed workflow; listed outcomes are design objectives, not demonstrated improvements.*

- Extend the mathematical analysis to other models and dimensions.
- Model realistic losses, disturbance distributions and hardware operations.
- Compare against established encodings and decoders at matched reliability or matched resource budgets.
- Measure recovery costs, decoding latency and throughput, auxiliary resources and scaling.
- Seek independent mathematical review and experimental collaboration before claiming a practical advantage.

<p align="center"><img src="../assets/geometry-aware-qec/qec-validation-roadmap.webp" alt="Proposed roadmap from mathematical results to engineering validation" width="790"></p>


*Roadmap illustration. Check marks denote proposed validation objectives, not completed experiments.*

## Explore the evidence

[**Reproduce the recovery calculation →**](../QUANTUM-RECOVERY.md) · [Frozen verification scripts](https://github.com/JasonSEFIDEFI/SEFI-PY/tree/f437656f92f06d8948e1241a0b41bb075361ceab/research/quantum_recovery/portable) · [Standard QEC benchmark](https://github.com/JasonSEFIDEFI/SEFI_QEC_Stack/tree/feat/quantum-benchmark-v1/benchmark_pipeline)

The [Aurora paper](https://doi.org/10.1038/s41586-024-08406-9) is relevant external background on modular photonic hardware, not a collaboration or evidence for this model. The [interactive photonics workbench](https://sefi-photonics-workbench.jasondurandutton.chatgpt.site/) is a related educational companion; current service availability has not been checked.

## Draft and rights notice

The full perspective manuscript remains private for faculty review at the author's request. It has not been peer-reviewed or accepted, and no AIU endorsement is represented. Figures 1, 2, 6–9 and the highlight in the full draft are AI-assisted conceptual artwork; Figures 3–5 are model-based or mathematical diagrams. Only selected figures are reproduced in this summary.

[Rights and provenance](RIGHTS.md) · [Portfolio rights and credits](../RIGHTS_AND_LICENSING.md) · [Research programme](../README.md)
