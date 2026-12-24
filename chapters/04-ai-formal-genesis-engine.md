# Chapter 4 · Theory Genesis in the Era of AI & Kernel Verification

English · [简体中文](04-ai-formal-genesis-engine.zh-CN.md) · [Prev: Historical Autopsies](03-historical-autopsies.md) · [Back to Overview](../README.md)

---

In the era of pen-and-paper calculation, completing a single cycle of *"micro-scale tables $\to$ barrier localization $\to$ symmetry-breaking operator invention $\to$ axiomatic distillation"* routinely consumed years or spanned multiple generations.

In the dual-engine era of **AI (symbolic/numerical exploration & high-throughput structural synthesis) $\times$ Formal Kernels (zero-axiom type checkers such as pure Lean 4)**, we can re-engineer human historical intuition into **hallucination-proof, reproducible, high-throughput discovery architectures**.

---

## 4.1 First Engineering Law: Strict Separation of Untrusted Exploration and Zero-Axiom Kernels

Unchecked LLM reasoning and floating-point scripts suffer from a fatal vulnerability in mathematics: **hallucinations and silent approximation leaks** (omitted degenerate branches, conflated asymptotic quantifiers, rounding artifacts masquerading as positive margins). Conversely, working exclusively inside an interactive theorem prover (ITP) suffers from **exploratory rigidity**, making rapid parameter-space experimentation costly before definitions stabilize.

A genuine discovery engine enforces a **strictly bifurcated Trust Boundary**:

```mermaid
flowchart LR
    subgraph Sandbox["Untrusted Exploratory Sandbox"]
        S1["Exact Rational RREF / Finite Micro-Labs"]
        S2["LP / SDP / Rayleigh Variational Solvers"]
        S3["CEGIS Counterexample & Ablation Search"]
        S4["AI Structural Conjectures & Reduction Sketches"]
    end

    subgraph Bridge["Zero-Trust Certificate Compiler"]
        B1["Float/Rational Vectors → Cleared-Denominator Int Tuples"]
        B2["Prime/Ideal Branches → Explicit Finite Witness DAGs"]
        B3["Open Analytic Inputs → Zero-Axiom Explicit Structure Params"]
    end

    subgraph Kernel["Zero-Sorry Formal Kernel"]
        K1["Unconditional Universal Algebraic/Analytic Core"]
        K2["One-Call Verified Positive Theorem Certificates"]
        K3["One-Call Verified Tombstone Certificates (No-Go / Barrier)"]
        K4["Honest Conditional Closure Bridges"]
    end

    S1 & S2 & S3 & S4 --> Bridge
    B1 & B2 & B3 --> Kernel
    K3 -. "Nullspace feedback drives next-round operator expansion" .-> S3
```

> [!CAUTION]
> **The Zero-Trust Rule**: The formal kernel **never trusts** external Python scripts, LP solvers, or unverified preprints. The exploratory sandbox is permitted any heuristic to *find* candidates, but every candidate must compile down to **exact integer inequalities, polynomial/ring identities, or explicitly isolated `structure` hypotheses** checked 100% deductively by the kernel (zero `sorry`, zero custom global `axiom`s).

---

## 4.2 The Five Automated Genesis Loops

Operationalizing the six generative mechanisms of Chapter 2 yields five concrete, self-driving discovery loops (Loops A–D target a single problem; Loop E targets cross-problem universality):

### Loop A: CEGIS Barrier-to-Observable Expansion Engine (Mechanisms I & IV)

Historically, researchers often spent months pushing estimates inside a model secretly locked by parity or local congruence aliasing. **Counterexample-Guided Inductive Synthesis (CEGIS)** compresses that cycle to minutes:

1. **Input**: Finite scale $N$, target functional $T(f)$ (e.g., prime-pair weight), and current observable set $\mathcal{O}_k = \{\Phi_1, \dots, \Phi_m\}$.
2. **Exact Nullspace Audit**: Compute exact rational RREF or exact simplex feasibility over $\mathbb{Q}$ for the observation matrix of $\mathcal{O}_k$, searching for a nonnegative alias pair $(f^+, f^- \ge 0)$ satisfying:
   $$\mathcal{O}_k(f^+) = \mathcal{O}_k(f^-) \quad \text{with} \quad T(f^+) > 0,\; T(f^-) = 0$$
3. **Automated Branching**:
   - **Alias pair found**: Automatically compile a **zero-axiom Tombstone Certificate** proving inside the kernel that *no decoder whatsoever* (even arbitrarily nonlinear) can recover $T$ from $\mathcal{O}_k$;
   - **Automated Ablation & Operator Selection**: Sweep a candidate pool of new operators (higher prime-power divisors, local quadratic characters, short off-diagonal convolution moments, nonlinear spectral moments) to identify the minimal-cost operator $\Phi_{\text{new}}$ satisfying $\Phi_{\text{new}}(f^+) \neq \Phi_{\text{new}}(f^-)$, append $\mathcal{O}_{k+1} = \mathcal{O}_k \cup \{\Phi_{\text{new}}\}$, and iterate;
   - **Alias cone empty**: Extract the exact rational Farkas dual multiplier $y^*$, clear denominators, and compile directly into a **zero-axiom positive lower-bound theorem certificate**!

### Loop B: Multidimensional Variational Kernel & Identity Synthesizer (Mechanisms II & III)

Modeled on Selberg, Vaughan, and Maynard, this loop turns "guessing miraculous auxiliary weights" into mixed numerical–symbolic compilation:

1. **Parameterized Basis Expansion**:
   - Parameterize candidate ring identities $\sum c_{i,j} (\zeta^{*i} * \mu_{\le U}^{*j})$ in a convolution ring; or
   - Expand symmetric polynomial bases $F(t_1, \dots, t_k) = \sum_{|\alpha| \le d} c_\alpha t^\alpha$ on the $k$-simplex $\Delta_k$ or piecewise envelopes over Buchstab branch trees.
2. **Offline Extremal Optimization**: Solve generalized eigenvalue problems (Rayleigh quotients $\lambda_{\max}(A,B)$), LPs, or SDPs / Sum-of-Squares (SOS) decompositions numerically in the sandbox to obtain optimal real coefficients $\mathbf{c}^*$.
3. **Rationalization & Cleared-Denominator Emission**: Project $\mathbf{c}^*$ onto integer tuples $\tilde{\mathbf{c}} \in \mathbb{Z}^M$ via a common denominator $D$ (e.g., $D = 10^6$ or continued-fraction approximants) and emit pure integer kernel definitions. The formal kernel never needs to know *how* the eigenvalue was found—checking a single cleared-denominator integer inequality `472749 < evalSieve` seals the unconditional theorem.

### Loop C: Micro-Lab Scaling Extractor & Late-Counterexample Hunter (Reverse Stage I)

Arithmetic conjectures and local phase identities frequently hold across all small primes yet collapse abruptly at large semiprimes or higher class-number discriminants (e.g., cone Hecke phases vanishing on all odd primes yet flipping sign at $101 \cdot 197 = 19897$, or single-shift Chebyshev Runge bounds failing on $84\%$ of odd indices).

1. **Multi-Scale Exact Sweeps**: Sweep candidate invariants $I(N)$ using exact integer/rational arithmetic (zero floating-point drift), tracking two signals simultaneously:
   - **Rigid Scaling Laws**: Exact growth of $\dim \ker \mathcal{O}(N)$, minimal symmetry-breaking thresholds $d_{\min}(N)$, and class-group orbit periods as functions of $N$;
   - **Adversarial Falsification**: Deliberately probe high-risk boundary regimes (large fundamental units, class-number-$4$/$8$ discriminants, special mod-$8$ residues, semiprime products) to trigger late counterexamples early.
2. **Dual Crystallization**: Surviving scaling laws are promoted to structural kernel lemmas; captured counterexamples are compiled immediately into **formal boundary/counterexample theorems** so future proof routes never wander back into falsified territory.

### Loop D: Honest Conditional Interfaces & Bidirectional Gap Squeezing (Mechanisms V & VI)

When attacking major open conjectures, two failure modes must be avoided equally: leaving a 95%-complete reduction unverified on scratch paper because one analytic input remains open, or polluting a formal codebase with global `axiom` / `sorry` declarations that counterfeit unconditional truth.

**Honest Conditional Interfaces** resolve this cleanly:

1. **Zero-Global-Axiom Encapsulation**: Package the exact unresolved analytic bottleneck (e.g., an explicit small-constant `abc` threshold, an off-diagonal bilinear dispersion bound, or a genus-$g$ height bound) as an ordinary Lean `structure AnalyticInput` passed explicitly as a theorem hypothesis:
   ```text
   theorem main_closure (h : AnalyticInput) : TargetConjecture
   ```
   The repository maintains **100% zero `sorry` and zero custom global axioms**, while forcing every downstream consumer to carry `h` transparently in its type signature.
2. **Bidirectional Gap Squeezing**:
   - **Top-Down Threshold Weakening**: Refine algebraic reductions, cube-scalings, and weight switches to demand progressively weaker constants/exponents in `AnalyticInput` (e.g., shrinking surviving open endpoint pairs from $338$ down to $19$);
   - **Bottom-Up Unconditional Expansion**: Expand unconditional ideal descents, Large Sieve dual bounds, mod-$p^2$ rigidity, and kernel primality engines from below;
   - **Quantitative Gap Dashboard**: Lock the exact numerical gap between top and bottom in machine-checked certificates (e.g., certifying a `3/5` function-field exponent against a `9/10` integer-domain blockage to isolate an exact `3/10` gap).

---

### Loop E: Dual-Flywheel Evolution — Target-Anchored Spiral Siege & Cross-Problem Stress-Testing (Chapter 6)

Loops A–D push structural breakthroughs inside a single problem, but when **the main target far exceeds current tools** or when one must verify **theoretical universality**, Loop E operates in two dual modes:

- **Mode E1 · Target-Anchored Spiral Siege (for over-hard main targets)**:
  1. **Direct Probe**: Attempt to prove the main target $P^*$ with the current theorem suite; upon hitting a wall, extract the exact failure gap $\Delta_k$;
  2. **Gap-Bound Side Problem**: Step back deliberately from $P^*$ and solve an intermediate associated problem $Q_k$ explicitly bound to the missing structure in $\Delta_k$;
  3. **Distill & Strengthen**: Distill the mechanism that solved $Q_k$ into a reusable unconditional card and merge it into the theorem suite as $V_{k+1}$;
  4. **Re-Attack Main Target**: Throw $V_{k+1}$ back against $P^*$—piercing $\Delta_k$ to uncover the next, deeper gap $\Delta_{k+1}$—and repeat until $P^*$ closes or $\Delta_k$ converges onto a recognized hard boundary frozen inside an Honest Conditional Interface (governed by the three guardrails in Chapter 6 §6.5: gap-binding, monotonic progress, and hard-boundary convergence).
- **Mode E2 · Cross-Problem Stress-Testing Flywheel (for universalization)**:
  1. **Deploy**: Select 3–5 frontier open problems with mutually distinct structure (product-set collisions, Sidon sets, powerful sums, shifted prime-factor chains, harmonic numerators) and attempt to close each with existing cards;
  2. **Failure Autopsy**: For each failure, answer exactly one question—*"Which universal structure is the current theorem missing?"*—and classify the gap as **domain too narrow** (e.g., primes $p$ only), **missing dual/pairing bridge** (e.g., difference energy without convolution–autocorrelation duality), or **one-sided polarity** (e.g., ascending divisibility chains without descending contraction);
  3. **Forge & Re-Fuse**: Encode the gap as a zero-dependency kernel card with a zero-axiom computational witness, merge it into $V_{n+1}$, and redeploy.

> [!NOTE]
> Mode E1 halts when **$P^*$ closes** or **$\Delta_k$ converges to a recognized hard boundary (handed off to Loop D's Honest Conditional Interface)**; Mode E2 halts when **two consecutive deployment rounds expose no new gap type**, or when a newly forged card independently reproduces an upstream proof skeleton (Chapter 6 §6.4–§6.5).

---

## 4.3 Standard Five-Layer Architecture for Formal Genesis Repositories

Combining all five loops yields a clean five-layer modular architecture for any new mathematical problem or toolkit:

| Layer | Module Role | Kernel Trust Level | Core Responsibility |
| :--- | :--- | :--- | :--- |
| **L1 · Pure Universal Core** | `lean/pure/*Core.lean` | **100% Unconditional Kernel Trust** | Zero-dependency commutative rings, convolution truncations, bilinear dispersion, observability kernels, sieve envelopes, and ideal reduction engines |
| **L2 · Compiled Positive Certificates** | `lean/pure/*Certs.lean` | **100% Unconditional Kernel Trust** | Cleared-denominator certificates emitted offline and verified in one call by L1 (branch closures, multi-branch sieve bounds, finite-range sweeps) |
| **L3 · Tombstone & Barrier Certificates** | `lean/pure/*BarrierCerts.lean` | **100% Unconditional Kernel Trust** | Zero-axiom impossibility theorems certifying exact alias pairs, Farkas cone barriers, explicit counterexamples, and method exponent gaps |
| **L4 · Honest Conditional Bridges** | `if/*Bridge.lean` | **Kernel-Checked Implication (Explicit Hypothesis)** | Physically isolated from unconditional directories; encapsulates open inputs as explicit `structure` parameters and proves end-to-end closure |
| **L5 · Exploratory & Compiler Toolchain** | `tools/*.py` | **Untrusted (Candidate Synthesis Only)** | Finite micro-labs, exact RREF ablation finders, LP/SDP variational solvers, adversarial counterexample hunters, and `Python → Lean` compilers |

---

## 4.4 Engineering Discipline: Ten Hard Lessons from Live Formal Combat

Every lesson below comes from real submissions, errors, and fixes in `GX-Math` and on the ProofMesh platform—engineering knowledge textbooks never record but every formalizer eventually pays for:

| # | Symptom | Discipline |
| :--- | :--- | :--- |
| 1 | Remote verification queues stall iteration | **Local-first**: compile with the identical local Lean version to zero errors and warnings before formal submission; use remote only for the trusted receipt |
| 2 | Huge exponents (`2^A`, `(log N)^64`) trigger kernel evaluation or `isDefEq` unfolding blow-ups | **Opaque constants**: abstract large powers into opaque local definitions (`L64`, `QN`) or existential constants (`∃ C`); never let the kernel unfold them |
| 3 | Pointwise inequalities inside one large proof keep failing | **Extract parameterized lemmas**: isolate pointwise indicator inequalities as standalone parameterized lemmas; the main proof only assembles |
| 4 | Platform forbids certain attributes (e.g., `@[fun_prop]`) | **Explicit composition**: chain analyticity/meromorphy lemmas explicitly instead of relying on forbidden automation |
| 5 | One submission exposes 5–9 small errors | **Batch fixes**: repair every reported error per round before recompiling |
| 6 | Decomposition abused for score farming (copying parent goals, vacuous children, false-premise closure) | **Non-degenerate decomposition**: every child must be non-trivial, independently true, and genuinely easier; if a parent looks false, report the counterexample and release |
| 7 | Prolonged absence of real progress | **Stop-loss pause**: set a no-progress time budget; on expiry, pause and log partial results and gaps to the ledger |
| 8 | Absolute local paths leak into docs and scripts | **Pre-publish sanitization**: scan the whole repository and convert to repository-relative paths as a mandatory pre-push check |
| 9 | Axiom conventions diverge between your modules and an external benchmark | **Third-party compliance audit**: run the benchmark's own audit script (e.g., `check_lean_kit.py`) over all modules for axiom and hypothesis-leak checks |
| 10 | Concrete finite facts are awkward to derive from general lemmas | **Zero-axiom computational witnesses**: use kernel-decidable computation on finite instances so certificates carry `NONE (0 axioms)`, serving as independent calibration points for general theorems |

---

**Next Chapter**: [Chapter 5 · Operational Playbook: Attacking an Open Conjecture from Zero](05-operational-playbook.md)
