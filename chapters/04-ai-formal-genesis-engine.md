# Chapter 4 · Theory Genesis in the Era of AI & Kernel Verification

English · [简体中文](04-ai-formal-genesis-engine.zh-CN.md) · [Prev: Historical Autopsies](03-historical-autopsies.md) · [Back to Overview](../README.md)

---

In the era of pen-and-paper calculation, completing a single cycle of *"micro-scale tables $\to$ barrier localization $\to$ symmetry-breaking operator invention $\to$ axiomatic distillation"* routinely consumed years or spanned multiple generations.

AI and numerical search can suggest candidates. Formal verification checks precise statements and exposes the assumptions needed for each deduction.

---

## 4.1 Separating exploration from kernel verification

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
        B3["Open analytic inputs → explicit structure parameters"]
    end

    subgraph Kernel["Formal kernel"]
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
> **Check the statement and its dependencies.** Lean checks the encoded claim under its hypotheses. Use `#print axioms` for each reported declaration. An empty list, standard axioms only, and a missing report are three different outcomes. Verify separately that external data encode the intended arithmetic objects.

---

## 4.2 The Five Automated Genesis Loops

Operationalizing the six generative mechanisms of Chapter 2 yields five concrete, self-driving discovery loops (Loops A–D target a single problem; Loop E targets cross-problem universality):

### Loop A: CEGIS Barrier-to-Observable Expansion Engine (Mechanisms I & IV)

**Counterexample-guided inductive synthesis (CEGIS)** alternates between candidates and counterexamples in a fixed finite model. Separate three questions before running the search.

1. **Fix the model.** Record the scale $N$, admissible inputs, a rational observation matrix $A$, and the target $T(f)=t^\top f$ with $t\ge0$.
2. **Recovering the value.** On the full nonnegative cone, exact RREF either gives $A^\top y=t$, so $T(f)=y^\top Af$, or a vector $v\in\ker A$ with $t^\top v\ne0$. Its positive and negative parts have equal observations and unequal values. Additional input constraints must hold for both parts.
3. **Testing positivity.** To disprove a decoder for $T>0$, find two admissible inputs with equal observations, one with positive target and one with zero target. On a cone, scale both so the positive value is $1$ and solve the resulting feasibility problem. A new row that separates this pair must still be tested on the remaining pairs.
4. **Certifying a strict lower bound.** For fixed feasible $Af=b,\ f\ge0$, check $A^\top y\le t$ and $b^\top y>0$. With $A=I_2$, $T(f)=f_1$ and $b=(0,1)$, recovery is unique and the target is zero. Absence of aliases alone gives no strict lower bound.

At $N=56$, exactly two moduli $1\le d<56$ separate the selected pair, $27$ and $45$. Chapter 6 shows that adding $45$ recovers the target, while adding $27$ leaves a counterexample. At $N=60$ the Lean certificate checks a linear combination of rows. The sign of the recovered value remains a separate question.

### Loop B: Multidimensional Variational Kernel & Identity Synthesizer (Mechanisms II & III)

Modeled on Selberg, Vaughan, and Maynard, this loop turns "guessing miraculous auxiliary weights" into mixed numerical–symbolic compilation:

1. **Parameterized Basis Expansion**:
   - Parameterize candidate ring identities $\sum c_{i,j} (\zeta^{*i} * \mu_{\le U}^{*j})$ in a convolution ring; or
   - Expand symmetric polynomial bases $F(t_1, \dots, t_k) = \sum_{|\alpha| \le d} c_\alpha t^\alpha$ on the $k$-simplex $\Delta_k$ or piecewise envelopes over Buchstab branch trees.
2. **Search for candidates.** Numerical optimization suggests coefficients. Its output alone gives no optimality certificate.
3. **Check an exact witness.** Rationalize the vector and clear denominators. In [MaynardRayleighCert](https://github.com/GhostXia/GX-Math/blob/main/parity-tools/MaynardRayleighCert.lean), Lean verifies $270602810/135106464>2002/1000$ on the supplied matrices. Python computes the simplex integrals. The floating estimate $1.965288$ concerns four trial functions and gives no global upper bound.

### Loop C: Micro-Lab Scaling Extractor & Late-Counterexample Hunter (Reverse Stage I)

Arithmetic conjectures and local phase identities frequently hold across all small primes yet collapse abruptly at large semiprimes or higher class-number discriminants (e.g., cone Hecke phases vanishing on all odd primes yet flipping sign at $101 \cdot 197 = 19897$, or single-shift Chebyshev Runge bounds failing on $84\%$ of odd indices).

1. **Multi-Scale Exact Sweeps**: Sweep candidate invariants $I(N)$ using exact integer/rational arithmetic (zero floating-point drift), tracking two signals simultaneously:
   - **Rigid Scaling Laws**: Exact growth of $\dim \ker \mathcal{O}(N)$, minimal symmetry-breaking thresholds $d_{\min}(N)$, and class-group orbit periods as functions of $N$;
   - **Adversarial Falsification**: Deliberately probe high-risk boundary regimes (large fundamental units, class-number-$4$/$8$ discriminants, special mod-$8$ residues, semiprime products) to trigger late counterexamples early.
2. **Dual Crystallization**: Surviving scaling laws are promoted to structural kernel lemmas; captured counterexamples are compiled immediately into **formal boundary/counterexample theorems** so future proof routes never wander back into falsified territory.

### Loop D: Honest Conditional Interfaces & Bidirectional Gap Squeezing (Mechanisms V & VI)

When attacking major open conjectures, two failure modes must be avoided equally: leaving a 95%-complete reduction unverified on scratch paper because one analytic input remains open, or polluting a formal codebase with global `axiom` / `sorry` declarations that counterfeit unconditional truth.

**Honest Conditional Interfaces** resolve this cleanly:

1. Package an unresolved input such as a bilinear dispersion bound in a Lean structure. Make each assumption explicit in the result.
   ```text
   theorem main_closure (h : AnalyticInput) : TargetConjecture
   ```
   Test that the hypotheses can hold. For global `ExplicitAbcAt 1 q K`, the [Nitaj counterexample in GX-Math](https://github.com/GhostXia/GX-Math/blob/main/erdos-364/if/P364ExplicitABCNonexistence.lean) rules out integer $K\le131,1134,4129$ for $q=3,4,5$ respectively. Implications in those ranges are vacuous.
2. **Bidirectional Gap Squeezing**:
   - **Weaken inputs.** Record which quantifiers, constants and exponents change. Test any coverage hypothesis against the original goal in its stated range.
   - **Bottom-Up Unconditional Expansion**: Expand unconditional ideal descents, Large Sieve dual bounds, mod-$p^2$ rigidity, and kernel primality engines from below;
   - **Check the remaining gap.** Verify that flags imply actual primality, shifts are correct and the enumerated lists are exhaustive. Record any missing proof as an input.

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
  3. Add a worked example and its dependency report before incorporating the result into $V_{n+1}$.

> [!NOTE]
> Mode E1 halts when **$P^*$ closes** or **$\Delta_k$ converges to a recognized hard boundary (handed off to Loop D's Honest Conditional Interface)**; Mode E2 halts when **two consecutive deployment rounds expose no new gap type**, or when a newly forged card independently reproduces an upstream proof skeleton (Chapter 6 §6.4–§6.5).

---

## 4.3 Standard Five-Layer Architecture for Formal Genesis Repositories

Combining all five loops yields a clean five-layer modular architecture for any new mathematical problem or toolkit:

| Layer | Module Role | Kernel Trust Level | Core Responsibility |
| :--- | :--- | :--- | :--- |
| **L1 · Pure Universal Core** | `lean/pure/*Core.lean` | **Encoded statement and its hypotheses** | Zero-dependency commutative rings, convolution truncations, bilinear dispersion, observability kernels, sieve envelopes, and ideal reduction engines |
| **L2 · Compiled Positive Certificates** | `lean/pure/*Certs.lean` | **Encoded statement and its hypotheses** | Cleared-denominator certificates emitted offline and verified in one call by L1 (branch closures, multi-branch sieve bounds, finite-range sweeps) |
| **L3 · Barrier certificates** | `lean/pure/*BarrierCerts.lean` | **Checked within the stated model** | Alias pairs, infeasible systems and explicit counterexamples with their domains and quantifiers |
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
| 10 | Finite examples | Check the exact instance and inspect `#print axioms` before labelling it axiom-free |

---

**Next Chapter**: [Chapter 5 · Operational Playbook: Attacking an Open Conjecture from Zero](05-operational-playbook.md)
