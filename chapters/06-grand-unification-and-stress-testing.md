# Chapter 6 · Cross-Pillar Unification, Multi-Card Robustness, and the Stress-Testing Flywheel

English · [简体中文](06-grand-unification-and-stress-testing.zh-CN.md) · [Prev: Operational Playbook](05-operational-playbook.md) · [Back to Overview](../README.md)

---

Chapters 1–5 suggest tools for stalled proofs. This chapter tests their scope, starting with a failed generalization and then examining which hypotheses survive a change of problem.

Section 6.1 reports a new test with commands and theorem names. The historical comparison of method cards in later sections uses [GX-Math @ aa7bfe4](https://github.com/GhostXia/GX-Math/tree/aa7bfe438c2306b303209de5e6019effa1007466). That snapshot contains 25 Lean modules in `parity-tools/` and 41 modules in `unified/` spanning cards 1–35.

---

## 6.1 A jump that cancels

**Correction.** This section previously inferred that one observable resolves arbitrary mixtures at every level from a unit gap on adjacent prime powers. The following inputs refute that inference.

Let $X_N=\{N-p:p<N,\ p\text{ prime}\}$ and allow arbitrary nonnegative weights $f$ on $X_N$. The observations and target are

$$
O_d(f)=\sum_{x\in X_N,\ d\mid x}f(x),\qquad
T(f)=\sum_{x\in X_N,\ x\text{ prime}}f(x).
$$

The baseline matrix $A$ includes all squarefree moduli and prime squares $1\le d<N$. The cubefree modulus $45=3^2\cdot5$ lies outside this family. Write $\tau(x)$ for the number of positive divisors and $M_k(f)=\sum_x f(x)\tau(x)^k$. Each $M_k$ is linear in the weights.

At $N=56$, put unit weight on the two complements in each row and zero elsewhere. All three inputs have identical $Af$.

| Complements | $T$ | $M_1$ | $M_2$ | $O_{27}$ | $O_{45}$ |
|---|---:|---:|---:|---:|---:|
| $45,3$ | 1 | 8 | 40 | 0 | 1 |
| $27,15$ | 0 | 8 | 32 | 1 | 0 |
| $9,15$ | 0 | 7 | 25 | 0 | 0 |

The first two inputs differ in $O_d$ only at $45$ and $27$, by $+1$ and $-1$ respectively. The two terms cancel in $M_1=\sum_{1\le d<N}O_d$. Adding $O_{27}$ separates the first two inputs but leaves the first and third indistinguishable. Adding $O_{45}$ gives an identity on all 16 coordinates,

$$
T=O_1-O_5-O_7-O_9-O_{11}-O_{17}-O_{39}+O_{45}.
$$

**What the original theorems establish.** For every prime $p$ and $m\ge2$, all $m$-free moduli fail to distinguish $p^{m-1}$ from $p^m$, while $\tau(p^m)-\tau(p^{m-1})=1$. The infinite strict hierarchy allows the input to grow with $m$. A fixed window has finite rank. The separate identity $Q(b+e_i)-Q(b+e_j)=2(b_i-b_j)$ concerns the sum of squares $Q$ and two unit increments on the same background $b$. Separation requires $b_i\ne b_j$.

### Choosing the next row

Write $e_x$ for the unit vector at $x$. Exact elimination gives $\operatorname{rank} A=14$. The following two independent vectors lie in the kernel and hence form a basis.

$$
u=e_9-e_{27},\qquad v=e_{45}+e_3-e_{15}-e_9.
$$

Record each row $r$ by its response $(r(u),r(v))$. The target has response $(0,1)$. Added rows recover the target exactly when their responses span a space containing $(0,1)$. Indeed, subtracting a suitable combination then leaves a row in the row space of $A$. If the test fails, a vector in the kernel annihilates all the added rows but has nonzero target. Its positive and negative parts rule out every decoder.

| Row | $O_{27}$ | $O_{45}$ | $M_1$ | $M_2$ |
|---|---|---|---|---|
| Response | $(-1,0)$ | $(0,1)$ | $(-1,1)$ | $(-7,15)$ |

Thus a single row works iff $r(9)=r(27)$ and $r(45)+r(3)\ne r(15)+r(9)$, where $r(x)=r(e_x)$. Every single positive integer moment fails the first condition. For instance the positive and negative parts of $15u+7v$ both give $M_2=352$, with targets $7$ and $0$. The two rows together work since $(M_2-7M_1)/8$ agrees with the target on the kernel.

The search starts with **squarefree moduli alone** and first adds $9$. The old rule then chose the cheap separator $27$ and still needed $45$. The new rule checks for a one-row recovery first, giving $9,45$. When no single row suffices, it uses the original cost order to separate the current witness. This greedy rule gives no guarantee of multistep optimality.

### Which moduli are indispensable?

Allow arbitrary nonnegative weights on the full interval $1,\ldots,B$. For a target row $t$, let $c=t*\mu$ with $\mu$ the Möbius function. **A family of divisibility rows determines the target exactly iff it includes every modulus with $c(d)\ne0$.**

Inversion gives $t(x)=\sum_{d\mid x}c(d)$, so the target is $\sum_{d\le B}c(d)O_d$. For necessity, take

$$
\delta_d=\sum_{x\mid d}\mu(d/x)e_x.
$$

For any $a$, $O_a(\delta_d)=\mathbf1_{a=d}$. The sum equals $\sum_{j\mid d/a}\mu(j)$ when $a\mid d$ and is empty otherwise. Thus $T(\delta_d)=c(d)$. Omitting a required $O_d$ makes the positive and negative parts of $\delta_d$ agree on every remaining observation.

For the prime indicator, $c(d)=\sum_{p\mid d,\ p\text{ prime}}\mu(d/p)$. For squarefree $d>1$ all terms have the same sign. When exactly one prime occurs twice and all others once, only the term removing a copy of the repeated prime survives. All other coefficients vanish. Thus the universal additions to the baseline are exactly $p^2s\le B$ with $s>1$ squarefree and $p\nmid s$. All cubefree moduli suffice.

**Necessity changes on a subset $X$.** With every other divisibility row available, $O_d$ is indispensable iff $c(d)\ne0$ and $\operatorname{supp}\delta_d\subseteq X$. Extend the weights by zero. Two inputs that may differ only in $O_d$ differ by a multiple of $\delta_d$, since the divisibility matrix is unit upper triangular. Several missing rows still require a joint test.

- At $N=56$, $\delta_{45}=v$. Even all the other moduli together cannot replace $45$.
- At $N=74$, $9\notin X_{74}$. The only single modulus that repairs the baseline is $27$, even though $c(27)=0$. This conclusion depends on the chosen baseline.
- At $N=140$, both $\delta_{99}$ and $\delta_{117}$ have support inside the window. Both moduli are missing, so no single divisibility row suffices.

### Retesting the two moments

With the baseline and $M_1,M_2$ fixed, the first failing even window in the scan is $110$. Take

$$
f=e_3+7e_{27}+e_{63},\qquad g=4e_9+e_{21}+4e_{81}.
$$

Only $O_{27},O_{63},O_{81}$ separate them, all outside the baseline. Their first three moments agree at $(36,152,672)$, yet their targets are $1$ and $0$. Grouping the weight difference by divisor count explains the cancellation,

$$
\sum_x(f(x)-g(x))z^{\tau(x)}=z^2(1-z)^4.
$$

Applying $(z\,d/dz)^j$ and evaluating at $z=1$ gives zero for $0\le j\le3$ and a gap of $24$ for $j=4$.

### From three moments to any fixed order

For distinct primes $p,q$ and $K\ge3$, define signed weights

$$
w_i=(-1)^i\binom{K+1}{i}+\mathbf1_{i=2}-\mathbf1_{i=4},\qquad
D=e_{p^2q}-e_{pq}+\sum_{i=0}^{K+1}w_i e_{p^{i+1}}.
$$

Squarefree rows depend only on prime support. The two mixed numbers cancel on those rows and the pure-power coefficients sum to zero. Among prime-square rows only $O_{p^2}$ could contribute, and it gives $1-w_0=0$. The sole weighted prime is $p$, with weight $1$. Since $\tau(p^{i+1})=i+2$, the two corrections to $w_i$ cancel the mixed contribution $z^6-z^4$, giving

$$
\sum_x D(x) z^{\tau(x)}=z^2(1-z)^{K+1}.
$$

The positive and negative parts of $D$ therefore agree on the baseline and first $K$ moments, with prime masses one and zero.

- **Full intervals.** Taking $p=2,q=3$ gives a counterexample for every $B\ge2^{K+2}$. No fixed number of initial moments works on all full intervals.
- **Actual windows.** Choosing $p=3,q=7,K=3$ recovers the example at $N=110$, since $w_4=0$. With $p=3,q=181,K=7$ and $N=8\,156\,260$, all 11 complements $3,9,\ldots,3^9,543,1629$ belong to $X_N$. In this order the coefficients of $D$ are $(1,-8,29,-56,69,-56,28,-8,1,-1,1)$. Both inputs have mass $129$. Their first seven moments agree and their eighth moments differ by $8! = 40320$. This was a targeted search with no minimality test.
- **Remaining gap.** Fix $p=3,q=181$. Simultaneous primality of all $N-x$ for the coordinates $x$ of the construction would put the witness in $X_N$. For every $K$, the coordinates occupy only zero modulo $3$, at most 46 classes modulo $181$ since $3^{45}\equiv1\pmod{181}$, and miss zero modulo every other prime. The existence of an allowed residue for each prime separately does not establish simultaneous primality. We have not shown that such a window exists for every $K$.

### Results on a fixed range

The table counts even windows where exact recovery fails. Every column retains the baseline. The last two add the indicated moments jointly. The third moment was tested after the failure at $110$. The separate seven-moment witness is outside the table.

| Even range | Windows | Baseline | Add $M_1$ | Add $M_2$ | Add first two | Add first three |
|---|---:|---:|---:|---:|---:|---:|
| $10$–$120$ | 56 | 13 | 9 | 8 | 1 | 1 |
| $122$–$1000$ | 440 | 266 | 252 | 242 | 191 | 152 |

**Reproduction and evidence.** Run `python -B parity-tools/tools/cegis_obs_loop.py --scan-moments` from GX-Math. Python counts windows by rational elimination and checks primality, divisibility rows and moments for the seven-moment witness. `CegisObsChainCerts.lean` checks the failures and repairs at $56$ and the three-moment counterexample at $110$. In `MobiusInversion.lean`, `divisibility_recovery_iff` proves the full-interval criterion for integer targets and nonnegative integer weights. The prime coefficient classification, subset corollary and construction for arbitrary orders are proved in this section. Positivity for a particular sequence requires a separate lower bound.

---

## 6.2 Horizontal Grand Unification: Smelting Shared Isomorphic Cores Across Pillars

Whenever a research repository accumulates two or more seemingly unrelated problem directories, the highest-leverage creative move is to pause vertical drilling and ask: **What hidden mathematical object are all of these pillars secretly rotating around?**

In `GX-Math`, three independently developed pillars turned out to share an exact isomorphic core—**prime-power valuation truncation and multiplicity-bounded dynamics**:

| Independent Pillar | Original Perspective & Objects | Limitation in Isolation | Shared Isomorphic Core |
| :--- | :--- | :--- | :--- |
| **Consecutive powerful numbers (`erdos-364`)** | Every prime factor $p$ of a positive $n$ has $v_p(n)\ge2$ | The radical records support | $6$ and $36$ have radical $6$. Only the latter is powerful. One must distinguish multiplicity one from multiplicity at least two |
| **Divisibility Dynamics (`divisor-dynamics`)** | Orbits $x_{t+1} = \operatorname{lcm}(x_t, D(x_t))$; terminal bound $v_p \le m-1$ | Combinatorial step bounds only | Terminal multiplicity $v_p \le m-1$ is `IsMFree m`; divisor collisions are $m$-truncated aliases |
| **Parity-Barrier Toolkit (`parity-tools`)** | `SameMTruncVal m` ladder & bilinear jump $\tau = \zeta * \zeta$ | Static integer pairs only; no dynamical orbits | `SameMTruncVal m` is an exact congruence invariant under $\operatorname{lcm}$ transitions |

These three examples suggest two distinct conclusions.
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
> **Testing reuse.** Similar decompositions suggest a shared lemma. Record the variables, hypotheses and conclusions, then test examples that played no part in designing the lemma. Report failures and extra assumptions. Retrospective similarity alone gives no evidence of predictive accuracy.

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
