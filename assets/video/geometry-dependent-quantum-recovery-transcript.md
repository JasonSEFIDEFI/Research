# Geometry-dependent quantum recovery — narrated video transcript

Jason Duran Dutton · Independent research · Submitted to AVS Quantum Science, December 20, 2026 (AQS26-AR-00298; no acceptance or peer review claimed).

AI-assisted video and synthetic narration. The scientific content summarizes the submitted manuscript and public CP001–CP014 research evidence.

**0:00** — Can a logical unitary always recover as much quantum information as a more general quantum operation?

**0:06** — This study constructs an exact counterexample using a four-level quantum register and two harmonic oscillators.

**0:12** — Each logical label determines two oscillator forces. First, the encoder displaces the oscillators. An unknown common momentum kick occurs, followed by ideal inverse encoding.

**0:23** — Discarding the oscillators produces a logical dephasing channel. Its correlation matrix is determined by differences in the force labels and the characteristic function of the kick distribution.

**0:35** — For centrally symmetric force labels, reversal-conjugation symmetry is sufficient for optimal unitary recovery, regardless of the kick distribution.

**0:44** — There is a second sufficient condition: diagonal phase equivalence to a real correlation matrix in dimension five or less. A single shifted Gaussian therefore cannot produce a strict advantage in this setting.

**0:58** — Asymmetry removes one sufficient condition, but it does not guarantee an advantage.

**1:04** — The recovery objective is entanglement fidelity, not logical error rate. General recovery optimizes over positive semidefinite correlation matrices with unit diagonal.

**1:14** — For a logical unitary, the optimization is restricted to rank-one phase vectors. A mixture of unitaries cannot improve on the best unitary, because fidelity is affine.

**1:25** — The original projector family has an exact optimum on an eight-by-eight kick grid, with tightly certified bounds for continuous momentum laws.

**1:33** — A separate rank-two projector achieves higher fidelity. Thirteen positive-probability momentum outcomes reconstruct the target correlation matrix exactly.

**1:43** — Matching primal and dual certificates prove that a recovery with two Kraus operators is optimal. It can be implemented using a fresh two-dimensional ancilla, followed by discarding that ancilla.

**1:55** — It requires no knowledge of the kick outcome and no access to the original oscillators. The exact optimal entanglement fidelity is seventeen over thirty-two, or zero point five three one two five.

**2:07** — Interval arithmetic, together with a rigorous continuum remainder, establishes a global unitary upper bound of zero point five two eight nine one six three.

**2:17** — The advantage over every logical unitary, and therefore every mixed-unitary recovery, is strictly greater than zero point zero zero two three three three seven.

**2:27** — Under independent isotropic Gaussian momentum broadening, the same fixed recovery retains fidelity greater than zero point five two four nine.

**2:36** — Its certified advantage remains above zero point zero zero one eight eight for every standard deviation from zero to zero point zero five, assuming ideal matched control.

**2:47** — Direct truncated oscillator propagation agrees with the analytical channel to approximately two point two four times ten to the minus fourteen, at a cutoff of sixty-four per mode.

**2:58** — The public checkpoint package contains exact certificates and executable verification. It also replayed successfully on a separate GitHub-hosted Linux runner.

**3:08** — These are model-specific mathematical results, not hardware measurements, high-fidelity memory performance, or a demonstration of fault tolerance.

**3:18** — The manuscript was submitted to A V S Quantum Science. Independent proof review, realistic noise characterization, and integration with established codes are the next steps.

**3:29** — Explore the public research summary and reproduce the certificates on GitHub.

Public evidence: https://github.com/JasonSEFIDEFI/SEFI-PY/tree/997957cc7fcb11343eeec53a5ceb7ec433ad4892/research/quantum_recovery/cp001-cp014
