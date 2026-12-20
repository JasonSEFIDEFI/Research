# Geometry-dependent quantum recovery — narrated video transcript

Jason Duran Dutton · Independent research · Submitted to AVS Quantum Science, December 20, 2026 (AQS26-AR-00298; no acceptance or peer review claimed).

AI-assisted video, synthetic narration. The scientific content summarizes the supplied submitted manuscript and public CP001–CP014 research evidence.

**0:00** — Can an ordinary logical unitary always recover as much quantum information as a more general operation?

**0:07** — This study constructs an exact counterexample, using a four level quantum register and two harmonic oscillators.

**0:14** — Each logical label prescribes two oscillator forces. The encoder displaces the oscillators, an unknown common momentum kick occurs, and ideal inverse encoding follows.

**0:25** — Discarding the oscillators produces a dephasing channel. Its correlation matrix is determined by force label differences and the characteristic function of the kick distribution.

**0:36** — For centrally symmetric force labels, reversal conjugation symmetry is sufficient for an optimal logical unitary, for any kick distribution.

**0:45** — A second sufficient condition is diagonal phase equivalence to a real correlation matrix in dimension at most five. A single shifted Gaussian therefore cannot give a strict advantage here.

**0:56** — Asymmetry can remove a sufficient condition, but it does not guarantee an advantage.

**1:01** — The recovery objective is entanglement fidelity, not logical error rate. General recovery optimizes over positive correlation matrices with unit diagonal.

**1:11** — For a logical unitary the correlation matrix is restricted to rank one phase vectors. No mixture of unitaries improves on the best unitary, since fidelity is affine.

**1:23** — The original projector family has an exact optimum on an eight by eight kick grid, and tightly certified bounds for continuous momentum laws.

**1:31** — A separate rank two projector achieves higher fidelity. Thirteen positive probability momentum outcomes reconstruct the same target correlation matrix exactly.

**1:41** — A two Kraus recovery is optimal by matching primal and dual certificates. It can be represented by a fresh two dimensional ancilla followed by discarding the ancilla.

**1:51** — It requires no access to the kick outcome or original oscillators. Its exact optimal entanglement fidelity is seventeen thirty-seconds, or zero point five three one two five.

**2:02** — Interval arithmetic and a continuum remainder certify the global unitary optimum below zero point five two eight nine one six three.

**2:10** — The advantage over every logical unitary, and thus every mixed unitary recovery, is greater than zero point zero zero two three three three seven.

**2:19** — Under independent isotropic Gaussian momentum broadening, the same fixed recovery retains fidelity greater than zero point five two four nine.

**2:28** — The certified advantage remains above zero point zero zero one eight eight for every standard deviation between zero and zero point zero five, with ideal matched control.

**2:38** — Direct truncated oscillator propagation agrees with the analytical channel to about two point two four times ten to the minus fourteen at cutoff sixty four per mode.

**2:48** — The public checkpoint package includes exact certificates and executable verification. It replayed successfully on a separate GitHub hosted Linux runner.

**2:57** — These are model specific mathematical results, not hardware measurements, high fidelity memory performance, or a demonstration of fault tolerance.

**3:06** — The manuscript was submitted to A V S Quantum Science. Independent proof review, realistic noise characterization, and integration with established codes are the next steps.

**3:16** — Explore the public research summary and reproduce the certificates on GitHub.

Public evidence: https://github.com/JasonSEFIDEFI/SEFI-PY/tree/997957cc7fcb11343eeec53a5ceb7ec433ad4892/research/quantum_recovery/cp001-cp014
