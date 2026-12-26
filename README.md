# GX-Genesis — The Epistemology and Architecture of Creating Mathematical Proofs, Theories, and Formal Tools

English · [简体中文](README.zh-CN.md)

## Overview

**`GX-Genesis`** studies how a stalled proof can suggest definitions, counterexamples and tests for candidate methods.

Textbooks and papers often present definitions, lemmas, theorems and corollaries in deductive order. This helps readers verify a proof but can hide preliminary computations and abandoned approaches.

We examine six research strategies from number theory, sieve methods, algebra and arithmetic geometry. Each needs a specific domain, target and failure condition. Selected examples come with Lean 4 certificates.

> [!IMPORTANT]
> **Working hypothesis**　Stating an obstruction precisely can help us choose the next observation to test. The historical examples are retrospective interpretations. Chapter 6 compares successful and failed candidates on the same inputs and shows how to falsify a plausible generalization.

---

## End-to-End Architecture of Theory & Proof Genesis

```mermaid
flowchart TD
    A["Stage I · Finite Micro-Lab & Dense Computation\nExact small-scale sweeps · Spotting anomalous rigidity & near-solutions"]
    B["Stage II · Direct Attack & Exact Failure Localization\nPinpointing the deadlock: Which term explodes? Which involution locks parity?"]
    C{"Stage III · Dual Barrier Audit\nSynthesizing nullspace alias pairs / Farkas certificates"}
    C1["Counterexample certificate\nRecord the domain, observations and quantifiers"]
    D["Stage IV · Injecting the Six Generative Mechanisms\n① Obstruction Reification  ② Exact Identity & Bilinear Dispersion  ③ Variational Relaxation\n④ Duality & Cross-Domain Dictionary  ⑤ Weight Switching & Asymmetric Coupling  ⑥ Tensor/Moment Amplification"]
    E["Stage V · Axiomatic Distillation & Kernel Decoupling (The Rising Sea)\nZero-dependency algebraic engine + Cleared-denominator certificates + Honest conditional interfaces"]
    F["Stage VI · Cross-Pillar Unification, Dual Flywheels & Spiral Siege\nDivergent Flywheel: Stress-test master theorem · Convergent Spiral: Hit wall on main target → solve linked problems → re-attack"]
    G["Deliverable: Universal Multi-Card Theory / Reusable Formal Toolkit"]

    A --> B
    B --> C
    C -- "Exact alias pair exists (unbreakable under current observables)" --> C1
    C1 -- "Expand observations and retest target recovery" --> D
    C -- "No witness found in this test. Check lower bounds separately" --> D
    D --> E
    E --> F
    F --> G
    F -. "Re-attacking main target / stress-test exposes next gap → forges Card n+1" .-> D
```

---

## Monograph Chapters

| Chapter | Title | Core Question Addressed | Links |
| :--- | :--- | :--- | :--- |
| **Chapter 1** | **Reverse Epistemology: Discovery Order vs. Deductive Exposition** | Why does thinking in textbook order fail to produce new proofs? What are the 5 reverse stages of real discovery and the 3 classic anti-patterns? | [EN](chapters/01-reverse-epistemology.md) · [中文](chapters/01-reverse-epistemology.zh-CN.md) |
| **Chapter 2** | **The Six Generative Mechanisms of Proof & Theory Creation** | What concrete operator templates do pioneers apply to pry open deadlocks and synthesize new mathematical structures? | [EN](chapters/02-six-generative-mechanisms.md) · [中文](chapters/02-six-generative-mechanisms.zh-CN.md) |
| **Chapter 3** | **Historical Autopsies: How Five Classic Deadlocks Birthed New Theories** | How were Kummer's ideals, Selberg–Chen sieves, Vaughan's bilinear method, Maynard's variational weights, and Weil–Deligne trace methods forced into existence? | [EN](chapters/03-historical-autopsies.md) · [中文](chapters/03-historical-autopsies.zh-CN.md) |
| **Chapter 4** | **Theory Genesis in the Era of AI & Kernel Verification** | How do we upgrade human intuition into five closed-loop discovery engines pairing an untrusted exploratory sandbox with a formal kernel and dependency reports, and what engineering discipline did live combat teach? | [EN](chapters/04-ai-formal-genesis-engine.md) · [中文](chapters/04-ai-formal-genesis-engine.zh-CN.md) |
| **Chapter 5** | **Operational Playbook: Attacking an Open Conjecture from Zero** | Faced with a brand-new problem, what do we compute on Day 1, when do we pivot to proving a barrier, how do symptoms map to mechanisms, and when do we move to cross-problem universalization? | [EN](chapters/05-operational-playbook.md) · [中文](chapters/05-operational-playbook.zh-CN.md) |
| **Chapter 6** | **Mixtures, reuse and unified theorems** | Why does $45$ work at $N=56$, why does $27$ work at $N=74$, and why do the first three moments fail together at $N=110$? Which hypotheses survive a change of problem? | [EN](chapters/06-grand-unification-and-stress-testing.md) · [中文](chapters/06-grand-unification-and-stress-testing.zh-CN.md) |

---

## Quick-Reference Matrix of the Six Generative Mechanisms

| Mechanism | Triggering Symptom (Deadlock Shape) | Pivotal Structural Move | Historical Archetype | Modern Formal / Engineering Realization |
| :--- | :--- | :--- | :--- | :--- |
| **I. Obstruction-to-Structure** | Failure of uniqueness, injectivity, or recoverability | Reify the map's kernel $\ker \Phi$ or cokernel as a first-class invariant rather than discarding it | Kummer's ideal class group; Selberg's parity counterexample | Exact RREF alias-kernel extraction $\ker \mathcal{O}$ & unrecoverability theorems |
| **II. Exact Decomposition & Bilinear Dispersion** | Violent single-variable oscillation; direct summation error explodes | Split via exact ring convolution identities into Type-I + Type-II; bound one coefficient family by its norm using Cauchy–Schwarz | Vinogradov $\to$ Vaughan $\to$ Heath-Brown; Linnik dispersion | Abstract convolution-ring truncation + bilinear diagonal/off-diagonal Gram engines |
| **III. Variational Relaxation & Lifting** | Hard indicator functions lock up, missing the target threshold by an $O(1)$ factor | Envelope discrete indicators with parameterized quadratic/multidimensional kernels; optimize Rayleigh quotients or LP/SDPs | Selberg $\Lambda^2$-sieve; Maynard–Tao multidimensional sieve | Offline LP/SDP/eigenvalue synthesis $\to$ cleared-denominator integer kernel certificates |
| **IV. Duality Flip & Cross-Domain Dictionary** | Apparent global conspiracy or intractable pointwise behavior in primal space | Flip to spectral/dual space via Fourier/Mellin, Schur–Gram transpose, Farkas duality, or function-field geometry | Hardy–Littlewood circle method; Large Sieve; Weil–Deligne $\mathbb{F}_q[T]$ analogy | Schur–Gram dual bounds, Farkas cone barrier certificates, dual-domain exponent trackers |
| **V. Strategic Shift & Asymmetric Switching** | Target protected by an exact involution symmetry (e.g., parity flip $T^2=\mathrm{id}$) | Relax target by half a step; use linear weight switches or scale-asymmetric coupling to route bad terms into bilinear control | Chen's $1+2$ switching principle; Friedlander–Iwaniec asymmetric sieve | Branch-switching identities + cleared-denominator positive-margin verifiers |
| **VI. Axiomatic Distillation & Tensor Amplification** | Ad-hoc patches proliferate, or an uncontrolled constant $C$ spoils asymptotic bounds | Amplify via tensor powers / high moments to kill $C$; extract minimal algebraic interfaces to turn tricks into reusable engines | Weil–Deligne tensor-power trick; Noether–Grothendieck axiomatics | Zero-dependency pure kernel cores + separated data certificates + honest conditional `structure`s |

---

## Synergy with Machine-Checked Research

The methodology codified here operates in direct tandem with ongoing formalizations in [`GX-Math`](https://github.com/GhostXia/GX-Math):

- **From method to test.** `GX-Genesis` proposes candidate operators, specifies what would refute them and records the input domain and target for each test.
- **Worked examples.** [parity-tools](https://github.com/GhostXia/GX-Math/tree/main/parity-tools) has 25 Lean modules including CEGIS row identities and Maynard matrix certificates. [unified](https://github.com/GhostXia/GX-Math/tree/main/unified) covers arithmetic observability and prime-pair criteria. Chapter 6 compares their hypotheses, examples and counterexamples.

## Repository Conventions

- `README.md` / `README.zh-CN.md` — Master thesis, end-to-end architecture diagram, and mechanism index
- `chapters/NN-<topic>.md` — Full English monograph chapters
- `chapters/NN-<topic>.zh-CN.md` — Full Simplified Chinese monograph chapters (structurally mirrored 1-to-1)
