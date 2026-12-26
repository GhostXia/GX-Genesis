# Chapter 6 · Cross-Pillar Unification, Multi-Card Robustness, and the Stress-Testing Flywheel

English · [简体中文](06-grand-unification-and-stress-testing.zh-CN.md) · [Prev: Operational Playbook](05-operational-playbook.md) · [Back to Overview](../README.md)

---

Chapters 1 through 5 answered **how to crack a single open bottleneck and forge a first-generation tool**. Yet truly dominant mathematical theories—such as algebraic number theory, étale cohomology, or Arithmetic Tensor Geometry (ATG)—never remain single-problem devices; they mature into **universal theorem frameworks** governing an entire landscape of problems.

The examples come from [GX-Math @ aa7bfe4](https://github.com/GhostXia/GX-Math/tree/aa7bfe438c2306b303209de5e6019effa1007466). Its `parity-tools/` directory has 25 Lean modules and `unified/` has 41 modules spanning cards 1–35. We trace how the early ten-card suite grew and examine the limits of the later criteria.

---

## 6.1 The Three-Stage Rocket: Late Counterexample $\to$ Infinite Hierarchy $\to$ Cross-Level Jump Operator

Live execution of Loops A and C (Chapter 4) revealed a recurring three-stage ascent from a single finite anomaly to an infinite structural theorem and its nonlinear resolution:

```mermaid
flowchart LR
    A["Stage 1 · Capture Late Counterexample\nMulti-round CEGIS catches N = 56:\nall squarefree moduli + all p² still admit an alias pair\n(0-axiom tombstone p2_blind_unrecoverable_N56)"]
    B["Stage 2 · Distill Infinite Blindness Hierarchy\nRefuse ad-hoc patching; prove for all m ≥ 2:\nany m-free divisibility observable confuses p^(m-1) with p^m\nker O_(2-free) ⊋ ker O_(3-free) ⊋ …"]
    C["Stage 3 · Orthogonal Jump Operator\nAbandon infinite linear patching;\ninject single bilinear τ = ζ * ζ & asymmetric 2nd moment\njumping the entire infinite hierarchy at once via τ(p^m) - τ(p^(m-1)) = 1"]

    A --> B --> C
```

### Core Methodological Lessons
1. **Promote Every Late Counterexample to a Parameterized Hierarchy**: When $p^2$ observables closed $N=60$ yet failed at $N=56$ until $3^3 = 27$ was injected, routine engineering would keep appending $p^3, p^4$ ad infinitum. Theory genesis immediately recognizes the underlying $m$-truncated $p$-adic valuation quotient and proves **the entire infinite strictly descending nullspace ladder** in one stroke.
2. **Terminate Infinite Linear Ladders with Orthogonal Jump Operators**: Proving that linear observables require infinitely many levels to exhaust a blindness hierarchy is the clearest possible directive to **change the algebraic degree of the operator**. A single parameter-free bilinear convolution observable $\tau = \zeta * \zeta$ ($\tau(p^k) = k + 1$), paired with the asymmetric background quadratic-moment jump
   $$Q(v + e_i) - Q(v + e_j) = 2(v_i - v_j),$$
   pierces every level $m \ge 2$ of the linear hierarchy simultaneously with unit margin.

---

## 6.2 Horizontal Grand Unification: Smelting Shared Isomorphic Cores Across Pillars

Whenever a research repository accumulates two or more seemingly unrelated problem directories, the highest-leverage creative move is to pause vertical drilling and ask: **What hidden mathematical object are all of these pillars secretly rotating around?**

In `GX-Math`, three independently developed pillars turned out to share an exact isomorphic core—**prime-power valuation truncation and multiplicity-bounded dynamics**:

| Independent Pillar | Original Perspective & Objects | Limitation in Isolation | Shared Isomorphic Core |
| :--- | :--- | :--- | :--- |
| **Consecutive powerful numbers (`erdos-364`)** | Every prime factor $p$ of a positive $n$ has $v_p(n)\ge2$ | The radical records support | $6$ and $36$ have radical $6$. Only the latter is powerful. One must distinguish multiplicity one from multiplicity at least two |
| **Divisibility Dynamics (`divisor-dynamics`)** | Orbits $x_{t+1} = \operatorname{lcm}(x_t, D(x_t))$; terminal bound $v_p \le m-1$ | Combinatorial step bounds only | Terminal multiplicity $v_p \le m-1$ is `IsMFree m`; divisor collisions are $m$-truncated aliases |
| **Parity-Barrier Toolkit (`parity-tools`)** | `SameMTruncVal m` ladder & bilinear jump $\tau = \zeta * \zeta$ | Static integer pairs only; no dynamical orbits | `SameMTruncVal m` is an exact congruence invariant under $\operatorname{lcm}$ transitions |

Welding all three pillars inside a single zero-dependency kernel module immediately produced unified theorems unstatable within any single pillar:
1. **Full-Orbit Dynamical Aliasing Invariance**: Every powerful number $n > 1$ and its squarefree radical $\mathrm{rad}(n)$ generate **identical rule outputs $D(x_t) = D(y_t)$ across all steps $t \ge 0$** under *every* squarefree-observable dynamical rule $D$;
2. **Bilinear Separation & Unified Orbit-Growth Lock**: The single bilinear observable $\tau = \zeta * \zeta$ strictly separates every powerful number from its radical ($\tau(\mathrm{rad}(n)) < \tau(n)$) while growing monotonically along every strict divisibility chain—locking **orbit length $k$, multiplicity cap $m-1$, and distinct prime factor count $\omega(x_k)$** into one universal inequality:
   $$\tau(x_0) + k \le \tau(x_k) \le m^{\omega(x_k)}.$$

---

## 6.3 The Multi-Card Maturation Architecture: From Toy Rigidity to Robust Universal Theory

Why do many novel definitions remain fragile "toy lemmas" while landmark frameworks (such as Arithmetic Tensor Geometry or modern dispersion sieves) conquer noisy open problems? Live combat exposed a crisp structural law: **a first-generation unified theorem usually captures only Card 1 (zero-noise rigidity); turning it into a battle-ready framework requires forging Cards 2–4.**

### Card 1 · Zero-Noise Exact Algebraic Rigidity
Establish exact quotient spaces, nullspace ladders, dynamical invariants, and exact jump operators under noiseless hypotheses (`SameMTruncVal m` and $\tau$-separation).

### Cards 2 & 3 · Dual-Error Decomposition ($Y = Z + G + L$) & Orthogonal Quantitative Lower Bounds
In real analytic and combinatorial problems, the true signal $Z$ is simultaneously corrupted by **two fundamentally opposite species of error**:
$$Y = Z + G + L$$
- **$G \in \ker \mathcal{O}$ (Algebraic / $p$-adic Blind-Spot Error)**: Arbitrarily huge in $L^\infty$ and $L^2$ norm, yet confined strictly inside the nullspace of an observable projection or modular balance condition;
- **$L$ (Archimedean / Statistical Energy Error)**: Outside the algebraic nullspace, but controlled in $L^2$ norm or $2k$-th moment ($\|L\|_2 \le E$).

**The Hardening Formula**: Pair the observation against a dual witness or quadratic energy functional orthogonal to $\ker \mathcal{O}$—**annihilating arbitrarily large blind-spot noise $G$ with zero residual** (e.g., mod-$p$ balanced noise leaves prime-modulus Ramanujan energy strictly invariant: $E_p(w + g) = E_p(w)$)—while bounding $L$ via Cauchy–Schwarz:
$$\langle y, G \rangle = 0 \;\land\; \|y\|_2^2 E^2 < (\langle y, Y \rangle - M)^2 \implies M < \langle y, Z \rangle.$$

### Card 4 · Complex-Free Integer Additive–Multiplicative Spectral Coupling
Micro-lab probing of signed divisor collisions (`qdz960`) uncovered an empirical cancellation ratio exceeding **$12{,}000\times$** (`7.7845` under triangle-inequality absolute values vs. `0.000617` retaining Möbius/Ramanujan signs).

**Strategic De-Complexification**: Classical expositions prove positivity of Ramanujan collision sums via complex exponentials $\sum_{(a,q)=1} \bigl|\sum_{x \in A} e(ax/q)\bigr|^2 \ge 0$, dragging heavy complex-analysis dependencies into formalization. By expanding $c_q(x - y)$ via pure integer Kluyver–Möbius convolution instead, one proves the exact additive–multiplicative spectral identity in **100% pure `Int` (zero complex numbers, zero external libraries)**:
$$\sum_{x, y \in A} c_q(x - y) = \sum_{d \mid q} d\,\mu(q/d) \sum_{r < d} A(d, r)^2 = \varphi(q)|A| + \sum_{\substack{x,y \in A \\ x \neq y}} c_q(x - y),$$
Variance identities give $E_q(A)\ge0$ at prime and prime-power moduli. Under balanced noise, $E_p(w_{\rm obs})>2E_p(l)$ forces positive true energy. An off-diagonal conclusion requires accounting for the diagonal term. A singleton already has positive total energy.

---

## 6.4 "Problems Forge Theories": The Cross-Domain Stress-Testing Flywheel

Once a multi-card master theorem compiles, how do we ensure genuine **universality** rather than self-contained circularity?

Combat validated the highest-level evolutionary loop in theory genesis: **Never wait for a theory to look complete before applying it; hurl the current master theorem against five diverse frontier open problems, and use every *"Why can't our theorem solve this yet?"* diagnosis to forge the next universal card.**

```mermaid
flowchart TD
    M["Current Master Theorem Suite\n(Grand Unification Master V_n)"]
    T["Cross-Domain Frontier Stress-Test Matrix\nCRT product collisions / Sidon sets / Powerful factorials / Shifted P+ chains / Harmonic numerators"]
    D{"Exact Failure Autopsy:\nWhy does V_n fail to close this problem?"}
    G1["Gap Type 1: Domain Too Narrow\n(Prime p only; missing prime powers p^k & composite CRT tensors)"]
    G2["Gap Type 2: Missing Dual Pairing\n(Difference energy only; missing convolution–autocorrelation & Fejér pairing)"]
    G3["Gap Type 3: One-Sided Polarity\n(Bottom-up truncation & ascending chains only; missing top-layer collapse & descending contraction)"]
    U["Synthesize a new card (Card n+1)\nCompile and inspect examples, hypotheses and axiom reports"]

    M --> T --> D
    D --> G1 & G2 & G3
    G1 & G2 & G3 --> U
    U -- "Re-fuse into Master Suite V_(n+1)" --> M
```

### Three-Round Live Stress-Test Ledger

| Round | Frontier Target Problems | Diagnosed "Why It Fails" Gap | Universal Card Forged & Verified |
| :--- | :--- | :--- | :--- |
| **Round 1** | `p1095` (mod $Q=\prod p^2$ collisions), `p1103` (Sidon mod $p^2$), `p1108/p365` (powerful sums) | ① Card 4 held only for prime $p$, failing on $p^2$ and $p^k$; ② lacked pigeonhole collision lower bound; ③ lacked additive $p$-adic valuation barrier | **Card 5A (`RamanujanTreeCRT`)**: ① **$p$-adic tree fiber variance identity** for all $p^k$: $p E_{p^k}(w) = p^{k-1}\sum_{s,a}(p W(p^k, s+ap^{k-1}) - W(p^{k-1},s))^2 \ge 0$; ② Cauchy–Schwarz mod-$d$ collision bound; ③ ultrametric $m$-powerful additive obstruction |
| **Round 2** | `p1095` (gluing prime-power factors $p^2$ up to composite $Q = \prod p^2$) | Possessed prime-power positivity $E_{p^k} \ge 0$, but lacked multiplicative tensor gluing across coprime moduli | **Card 5B (`RamanujanTensorFactorization`)**: Pure-`Int` coprime divisor bijection, $\mu(ab)=\mu(a)\mu(b)$, $c_{q_1 q_2} = c_{q_1} c_{q_2}$, and **exact tensor energy factorization** $E_{q_1 q_2}(w_1 \otimes w_2) = E_{q_1}(w_1) E_{q_2}(w_2)$ |
| **Round 3** | `p1095` (shifted progression $X + L\cdot[0,R)$) & `p291` / `p1055` | ① Target set is an additive convolution $u *_Q v$, not a pure tensor; ② Card 1 covered only bottom truncation and ascending chains, missing top-$v_p$ collapse and descending shifts | **Card 6 (`ConvolutionAutocorrelation`)**: Pure-`Int` **convolution–autocorrelation Plancherel duality** $\sum (u *_Q v)^2 = \sum_h \mathrm{auto}(u,h)\mathrm{auto}(v,h)$, **AP Fejér pairing**, and CRT autocorrelation multiplicativity (independently converging onto the exact upstream proof skeleton!); plus exact specification of dual **Card 7** |

> [!IMPORTANT]
> **The Convergence Criterion for Canonical Theory**: When a new card derived purely from first principles to patch a gap in your unified framework (such as Card 6's Fejér autocorrelation pairing and CRT multiplicativity) independently reproduces the exact structural decomposition discovered separately on a frontier benchmark problem, your theory has locked onto **canonical mathematical reality**.

---

## 6.5 Target-Anchored Spiral Siege: Hit Wall $\to$ Strengthen via Linked Problems $\to$ Re-Attack

Section 6.4 describes a **divergent flywheel anchored on an existing master theorem**; when confronting an **over-hard main target $P^*$** far beyond current tools (such as Fermat's Last Theorem, binary Goldbach, or high-genus Diophantine conjectures), live discovery runs its **exact dual—a convergent spiral siege anchored on $P^*$**:

> **Core Loop**: Attempt to prove the main target $P^*$ with current tools $\longrightarrow$ hit a wall and extract the exact gap $\Delta_k$ $\longrightarrow$ step back deliberately to solve an associated intermediate problem $Q_k$ bound to $\Delta_k$, distilling its mechanism to strengthen your theorem suite $\longrightarrow$ re-attack $P^*$ with the stronger theory $\longrightarrow$ pierce $\Delta_k$ to uncover a deeper gap $\Delta_{k+1}$ $\longrightarrow$ repeat spirally.

```mermaid
flowchart TD
    P["Anchor Over-Hard Main Target P*"]
    A["Round k Direct Attack\nAttempt P* with current theorem suite V_k"]
    B{"Closed directly?"}
    WIN["Main Target P* Unconditionally Proved"]
    G["Hit Wall & Extract Exact Gap Δ_k\n(missing algebraic domain / dual bridge / error bound)"]
    HARD{"Does Δ_k hit a recognized hard boundary?\n(e.g., GRH / tower height / pointwise Möbius)"}
    COND["Controlled Convergence Exit:\nFreeze Δ_k into Honest Conditional Bridge (if/)\nPreserve all Round 1..k unconditional theorems"]
    SIDE["Detour to Linked Problem Q_k\n(strictly bound to Δ_k; no aimless side-quests)"]
    UP["Distill Q_k win into a universal card\nStrengthen theorem suite: V_k → V_(k+1)"]

    P --> A --> B
    B -- "Yes" --> WIN
    B -- "No" --> G --> HARD
    HARD -- "Yes (prevent infinite spin)" --> COND
    HARD -- "No" --> SIDE --> UP
    UP -- "Re-attack P* with V_(k+1)\nVerify monotonic advance to Δ_(k+1)" --> A
```

### Dual-Flywheel Comparison: Convergent Spiral vs. Divergent Flywheel

| Dimension | Convergent Spiral (§6.5 · Target-Anchored) | Divergent Flywheel (§6.4 · Cross-Problem Stress-Test) |
| :--- | :--- | :--- |
| **Fixed Anchor** | A single over-hard main target $P^*$ | An existing multi-card master theorem $V_n$ |
| **Primary Purpose** | Peel an intractable target layer by layer using linked problems to forge stronger weapons | Audit the universality of $V_n$ and prevent closed-world overfitting |
| **Historical Archetype** | Wiles on Fermat's Last Theorem (hit wall $\to$ solved Galois deformation & Taylor–Wiles patching $\to$ re-attacked) | Grothendieck's Rising Sea; cross-domain generalization of Large Sieve / dispersion methods |
| **Halting Criterion** | $P^*$ closes, or $\Delta_k$ converges to a recognized hard boundary frozen in `if/` | Two consecutive deployment rounds expose no new gap class, or isomorphic collision with upstream proof skeletons |

### Three Hard Guardrails Preventing Spiral Degeneration

1. **Gap-Bound Side Selection (Anti-Side-Quest Drift)**: Never pick $Q_k$ merely because it shares a topic tag with $P^*$. $Q_k$ must target the exact missing structure named in $\Delta_k$, and every win on $Q_k$ must be distilled into a problem-independent unconditional card before returning to $P^*$.
2. **Monotonic Progress Criterion (Anti-Same-Wall Cycling)**: When re-attacking $P^*$ with $V_{k+1}$, verify measurable advance—either $\Delta_k$ breaks to reveal a deeper gap $\Delta_{k+1}$, or $\Delta_k$ shrinks quantitatively (lower threshold exponent or fewer open branches). If $V_{k+1}$ stalls on the **exact same nullspace or dual barrier**, the linked problem was mis-targeted; trigger a Phase 2 dual barrier audit immediately rather than grinding more similar side problems.
3. **Hard-Boundary Convergence (Anti-Infinite Spin)**: Once a layer $\Delta_k$ is diagnosed as colliding with a recognized open wall in mathematics, exit the spiral cleanly—encapsulate `Δ_k → P*` inside a zero-global-axiom `structure` bridge so all unconditional theorems forged across Rounds $1 \dots k$ stand immediately as reusable public infrastructure.

### Live Combat Addendum: Four-Control Anti-Artifact Protocol & Dual Collision (Mode-E1 Parity Spiral)

Four rounds of Mode-E1 spiral siege on the Parity Barrier in `GX-Math` established two mandatory micro-lab rules:
1. **Four-Control Anti-Artifact Protocol**: Never benchmark primes solely against all integers. In Round 2, short-interval Fano variance dropped sharply on primes (`0.768`), yet the `rough.25` ($N^{0.25}$-rough even-$\Omega$ composite) control matched it (`0.749`)—exposing a pure **roughness artifact** rather than parity breaking. Only observables that clear all four controls (`global 1+λ`, `rough 0.15`, `rough 0.25`, and Dirichlet character twists)—such as `bandDivCount` (`0.000` on primes vs. `+1.051` with zero decay on `rough.25`)—earn promotion to a formal card (Card 9).
2. **Empirical Collision Falsification + Kernel Catch**: In Round 4, numerical probing at $p = 3 \nmid N$ spiked by `4,876×`, refuting the naive conjecture $|R_p - R_{\text{unif}}| \le E_\perp$ and uncovering the exact linear cross-term $2 p D\,u_\perp(N \bmod p)$; Lean's kernel then caught a missing factor of $p$ in the initial manual algebra, locking Card 10B into an exact zero-error identity.

---

## 6.6 Anti-Pattern Audit: Conjunction Bundle vs. True Grand Unified Theorem

Once a repository grows via §§6.4–6.5 to 8–10 independent cards, it faces a subtle, high-level **structural anti-pattern**:

> [!CAUTION]
> **Anti-Pattern — The Conjunction-Bundle Fallacy**:
> Packing the independent input signatures of $n$ cards into one giant theorem returning `T₁ ∧ T₂ ∧ … ∧ Tₙ` (proved simply by `⟨thm1, thm2, ..., thmn⟩`) and calling it a "Grand Unified Theorem".
> While useful as an engineering **Suite Bundle / Entrypoint**, mathematically it is merely a **parallel tuple**—the cards share no unified object and generate no new theorem beyond their individual sum.

### Two Hard Structural Criteria for a True Grand Theorem

A multi-card framework crosses the threshold from a "toolbox bundle" to a **True Grand Unified Theorem** only when it satisfies at least one (ideally both) of the following criteria:

```mermaid
flowchart LR
    B["Suite Bundle\nA ∧ B ∧ C ∧ D\n(disjoint inputs, parallel tuple)"]
    M1["True Grand Theorem Form I:\nMother-Structure → Corollaries\nOne abstract object & one mother theorem;\nprior cards become 1-line specializations"]
    M2["True Grand Theorem Form II:\nEnd-to-End Chained Emergence\nOne shared input flows Card 1 → … → Card k,\nyielding a new theorem no single card can prove"]

    B -- "Abstract Distillation" --> M1
    B -- "End-to-End Chaining" --> M2
```

| Criterion | Conjunction Bundle (Suite Entrypoint) | Form I: Mother-Theorem $\to$ Corollaries | Form II: End-to-End Chained Emergence |
| :--- | :--- | :--- | :--- |
| **Input Coupling** | Mostly disjoint parameters per card | **One mother object** (e.g., a fibered weight space with projection $\pi$, involution $\sigma$, and $w = w_{\text{true}} + g + l$) | **One shared input** (same target $N$ and same decomposition $w_{\text{obs}} = w_{\text{true}} + g + l$) |
| **Proof Topology** | Flat parallel: `⟨p₁, p₂, …, pₙ⟩` | Star radiation: prove once, instantiate each card as a corollary | Serial relay: output of Card $i$ feeds directly as input of Card $i+1$ |
| **Mathematical Yield** | Zero emergent content (sum of parts) | Compresses proofs and exposes common structural DNA (unifying $E_p$, $E_{p^k}$, $R_{p^k}$, and autocorrelation) | **Emergent new theorem** (e.g., dual-error robust reflected parity/Goldbach survival surviving arbitrary $g \in \ker\mathcal{O}$) |
| **Naming Discipline** | Must be labeled honestly as a `Suite Bundle` | Earns the title **Unified Master Theorem** | Earns the title **End-to-End Master Theorem** |

> [!IMPORTANT]
> **Honest Naming Discipline**: Until a multi-card suite has been refactored into either a **Mother-Structure $\to$ Corollaries** hierarchy or an **End-to-End Chained Theorem**, its top-level `∧` aggregator must be explicitly labeled a **Suite Bundle** rather than a Grand Unified Theorem. Honestly auditing where cards are still merely parallel is the exact catalyst that forces out the next-generation mother abstraction.

### Additional Guardrail: Anti-Circular Premise Audit & Pre-Formalization Edge-Case Probing

When building honest conditional interfaces (e.g., `S5Input → MainGoal`) or absorbing external mechanisms, two extra audit rules apply:
1. **Audit for circularity.** If a premise is equivalent to the target on the stated domain, record the equivalence. A further reduction requires a condition that can be checked independently.
2. **Probe-Before-Absorb Edge-Case Discipline**: Even when an external mechanism looks airtight on paper (such as filtering triprimes via $(2 - \mathrm{bdc})(1 - \lambda)$ on rough windows), run a finite micro-lab sweep before writing a single line of Lean—live probing immediately caught prime-cube counterexamples $p^3 \in \{125, 1331, 4913, 6859\}$ where bare `bdc = 1` fails, forcing the upgrade to prime-power multiplicity `bandMult` and yielding a **stronger unconditional theorem requiring zero quartic bound**.

### Closing the non-ergodic case study

Cards 12–14 reduce a bilinear cone criterion to two components. `Delta11Input` requires actual counts, an error decomposition, an energy bound and the strict margin
$$4(A_{\rm obs}+B_{\rm obs})^2+12E_{\rm err}<(A_{\rm obs}-B_{\rm obs})^2.$$
[Card 14](https://github.com/GhostXia/GX-Math/blob/aa7bfe438c2306b303209de5e6019effa1007466/unified/NonErgodicMasterClosure.lean) constructs the full input at $N=48$ with $P=[3,43]$, $d_{\rm hi}=6$, $q=3$, observations $(3,-2)$ and $E_{\rm err}=1$, giving $16<25$. A numerical margin alone leaves the other hypotheses open. At $N=12$, $P=[3]$ and $d_{\rm hi}=q=3$, we have $3\mid9$ yet $A=0$. Amplification requires a separate proof of $A>0$.

---

## 6.7 Formal audits and asymmetric projections

### 1. Definitions and realizability

- Check each arithmetic definition and quantifier. Chen and Goldbach flags need proofs of the corresponding prime or $P_2$ property. Inspect `#print axioms` per declaration and check joint feasibility separately.
- Card 27 retains two sufficient conditions and [the covering master theorem](https://github.com/GhostXia/GX-Math/blob/aa7bfe438c2306b303209de5e6019effa1007466/unified/NonErgodicCoveringGrandMaster.lean) retains five. One context at $N=14$ satisfies all five, establishing realizability. Independence and coverage of all even integers remain unproved.
- Remove two kinds of unusable conditions. A violation of the proved mod-four factor rule is impossible. For $B\ne0$, the premise “no prime pair implies $B=0$” is already classically equivalent to existence of a pair.

### 2. Projections and quantifiers on closed sets

Factoring a finite integer computes Liouville's $\lambda(n)=(-1)^{\Omega(n)}$. The difficulty is estimating correlations. An odd quadratic Dirichlet character satisfies $\chi^2=1$ on units only, for example $\chi_4(2)=0$. Account for nonunits when using $(1\pm\chi)/2$ as indicators.

In [Card 24](https://github.com/GhostXia/GX-Math/blob/aa7bfe438c2306b303209de5e6019effa1007466/unified/SiphonConfinementAndFreeQuarks.lean) an edge $p\to q$ means that $q$ is a prime divisor of $N-p$. Under the theorem's hypotheses every nonempty closed set meets the small primes. At $N=2200$, the complements of $C=\{3,13,1471\}$ are $13^3,3^7,3^6$. Thus $C$ is closed and contains a vertex above $\sqrt{2200}$.

For $4\mid N$, $p\equiv1\bmod4$ and $N-p\ge3$, some prime factor of $N-p$ is $3\bmod4$. Reverse edges remain possible. At $N=128$, the closed set $\{3,5,7,11,13,23,29,41\}$ contains both $3\to5$ and $5\to3$ since $128-3=125$ and $128-5=123$.
