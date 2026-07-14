# Technique extraction — the Mulmuley–Shah bitsize hardening

How Mulmuley–Shah turned Carstensen's bitsize-oblivious shortest-path construction (φ(n, ∞) = n^Ω(log n)) into a poly-bitsize one (φ(n, O(log³n)) = n^Ω(log n)) — extracted from the full text as the template for open problem #1 (the same hardening for knapsack).

## Sources and access

- **Full text obtained ✓**: author copy at `https://people.cs.uchicago.edu/~pradyut/papers/path.pdf` — this is the **full 15-page JCSS version**, despite broken PDF metadata that makes some tools report 6 pages (`pdfinfo`/`pdftotext` see all 15; naive extractors stop at page 6, truncating exactly before the construction sections 4.2–4.6).
- Also obtained ✓ from the same page: **Shah's PhD thesis** (*Lower Bounds for Parallel Computation*, 114 pp.) and the Mulmuley–Shah **blocking-flows technical report** (11 pp.). The thesis contains **zero knapsack content** (grepped: no occurrence of "knapsack") — independent confirmation that the knapsack hardening was never attempted by this group.
- **Citation correction** (earlier files in this repo say "Mulmuley–Shah, CCC 2001"): the conference version is **CCC 2000** (15th IEEE Conference on Computational Complexity, pp. 14–21); the journal version is **JCSS 63(2):253–267 (2001)**.

## 1. What they prove

- **Theorem 1.3** (the hardened parametric bound): an explicit family of layered directed graphs G_n with edge weights linear in λ whose shortest-path optimal-cost graph has **2^Ω(log²n) breakpoints**, with all coefficients of bit-length **O(log³n)** (equivalently, magnitude 2^O(log³n)). Hence φ_sp(n, O(log³n)) = 2^Ω(log²n) = n^Ω(log n).
- **Theorem 1.4** (via Mulmuley's transfer theorem): Shortest Path cannot be computed in o(log n) steps on an **unbounded fan-in** PRAM without bit operations with poly(n) processors, even with edge weights restricted to O(log³n) bits. This is **tight**: repeated squaring of the (min,+) adjacency matrix runs in ε·log n steps in that model. Model detail: {+, min, max} have unbounded fan-in at unit cost; multiplication is bounded fan-in.
- **Corollary 1.5**: the bound transfers to **Weighted Bipartite Matching** by reduction — worth remembering as the pattern for propagating any future knapsack bound to other budget-constrained problems.
- Their stated motivation was weighted matching (not shortest path per se); shortest path was the tractable proxy.

## 2. The construction, mechanism by mechanism

The graph G_{m,n} is built by induction on m; each level multiplies the breakpoint count by n, giving n^m breakpoints; m = log n gives 2^Ω(log²n) breakpoints on n^O(1) vertices (≤ 2^m(2n−1) rows × 3^m columns).

**(a) The interval-oblivious gadget — the heart of the paper.** Splitting each optimal interval into n sub-intervals is trivial if the new weights may depend on the interval; the whole difficulty is a gadget whose weight functions are *independent of the interval*. Solution: a stronger inductive hypothesis (Lemma 4.1) with **free parameters** D₁, D₂ ∈ ℝ and an integer "twist" function g(r,i) with g(r,0) = 0, guaranteeing n vertex-disjoint optimal paths P_{i,j} per interval I_{j,m} whose costs obey the **affine transport identity**

> C(P_{i,j})(λ) = C(P_{0,j})(λ) + i·D₁·α_{d,m−1} + i·D₂·λ + g(r,i)  (j = nd + r)

The freedom in (D₁, D₂, g) is what lets one physical gadget serve all n^{m−1} intervals, and lets each recursive copy be *re-targeted* by its parent.

**(b) Self-similar intervals via stretching.** Intervals are defined recursively (α_{nd+r,m} = N·α_{d,m−1} + rN², β_{nd+r,m} = N·β_{d,m−1} + (r+1)N², with N > mn³, base [0, N²]): each level stretches the parameter scale by N and subdivides into n parts. Correspondingly, recursive copies receive **λ/N instead of λ** in their weight functions, so every copy operates in its native parameter range. This rescaling is a key bitsize mechanism: interval endpoints and breakpoint coordinates stay integers of magnitude N^O(m) — bit-length O(m log N) = O(log²n). (Mulmuley's Def. 3.1 counts **breakpoint coordinates**, not just data coefficients, in the bitsize β — a hardening must control both.)

**(c) The lower-envelope initializer.** Source edges w_{s,(i,1)}(λ) = i(i+1)/2 − iλ: n lines with distinct integer slopes −i whose lower envelope has breakpoints at consecutive integers — with the smallest possible integer coefficients. This converts "n candidate paths whose costs differ by i·(α_{j,m} − λ)-type terms" into n actual breakpoints per interval.

**(d) Mirror symmetry.** G_{m,n} = G^L ∪ G^M ∪ G^R where G^M is G^L reflected with edges reversed and G^R is a copy of G_{m−1,2n−1}. The reflection forces the optimal path to exit G^M at the same row it entered G^L (Lemma 4.2) — this is what makes path costs compose predictably. Optimality of mirrored paths is *not* automatic; it is enforced by scaling.

**(e) The scale-separation ladder — where the bitsize bound is won or lost.** Three constants K₁, K₂, K₃ per level. G^L/G^M costs are scaled by K₃, G^R by K₂, and the analysis imposes recurrences (§4.6.2, Eqs. 2–3): K₂/K₁ ≳ n^O(1)·max|h|/ε and K₃ ≳ n^O(m)(F₁ + K₂/K₁)/ε. Any deviation from the intended (mirror-symmetric) path structure costs ≥ K₃ε, which is made to dominate every gain available downstream. Solving the recurrences: (K₂/K₁)_r = n^{a(m−r)}, (K₃)_r = n^{b(m−r)} — **per-level multipliers of magnitude only n^O(m)**.

**(f) Homogenization.** The construction uses negative weights, but the graphs are layered, so a uniform positive shift per column restores nonnegativity without changing optimal-path structure.

## 3. The bitsize arithmetic

Total coefficient magnitude = product of the per-level multipliers:

> n^{b(1+2+⋯+m)} = n^{O(m²)} = 2^{O(log³n)} for m = log n ⇒ bit-length **O(log³n)**.

So the shape of the bound is **bitsize = O(levels² × log(per-level multiplier))**. MS needed polylog bitsize and got it because (i) only log n levels and (ii) per-level multipliers n^O(m) — quasi-polynomial, not exponential. This formula is the thing to instantiate for knapsack.

## 4. The transferable template

A Mulmuley–Shah-style hardening needs, abstractly:

- **(A) Self-composition**: an instance family closed under a composition that multiplies envelope complexity (here: series concatenation of layered graphs through the interval-splitting gadget).
- **(B) An affine transport identity with free parameters** (D₁, D₂, g): enough freedom that recursive copies can be re-targeted without changing their internal structure — this is what buys interval-obliviousness.
- **(C) A parameter-rescaling mechanism** (λ → λ/N per level) keeping every copy in its native range, with integral interval endpoints of magnitude N^O(levels).
- **(D) A scale-separation ladder** with per-level cost multipliers bounded by a *fixed* function of n (poly or quasi-poly), enforcing intended structure by domination.
- **(E) Control of breakpoint coordinates**, not just data coefficients (both enter Mulmuley's β).

## 5. Knapsack: what maps, what breaks *(analysis, not sourced)*

**The design-surface mismatch.** MS's freedom is *topological* — they design a graph. A parametric knapsack instance (profits p_i(λ) = a_i + b_iλ, weights w_i, capacity K) has **no topology; the only design surface is the numbers**. The natural analogue of "layers" is a **scale hierarchy in the weights** (e.g., blocks of items at weight scale W^ℓ), making the choice among blocks quasi-lexicographic in capacity — the budget constraint plays the role of graph structure.

**The multiplication problem.** Without the capacity constraint the value function is V(λ) = Σ_i max(a_i + b_iλ, 0) — breakpoints **add** (≤ n zero-crossings; this is the zonogon fact from the geometric dictionary: the unconstrained shadow has ≤ 2n vertices). Disjoint unions of item blocks Minkowski-add their value profiles, which also only adds breakpoints. So multiplication of breakpoint counts across levels — the engine of every construction of this type — **must come from capacity coupling**: the coarse-scale choice reshapes the residual capacity seen by fine scales, re-indexing the fine-scale envelope within each coarse interval. Carstensen's exponential lower bound must contain such a mechanism; identifying it is the single most important thing to extract from her paper.

**The quantitative slack is enormously in our favor.** Open problem #1 targets φ(n, **poly(n)**) = 2^Ω(n^δ) — poly bitsize, not polylog. By the §3 formula, with L levels the budget allows per-level multipliers up to 2^{n^c/L²}. If Carstensen's knapsack recursion (headline 2^Ω(√n), suggesting ~√n levels) grows coefficients by a *fixed factor* per level, poly bitsize may follow from careful bookkeeping alone, possibly without any new rescaling idea. **The threat scenario**: her construction squares coefficients per level (w_{ℓ+1} ~ w_ℓ²-type recursions), giving doubly-exponential magnitudes that no poly-bitsize budget survives — then a genuinely new mechanism (the knapsack analogue of λ/N-rescaling + the K-ladder) is required, and that is the actual research problem. Her constant-magnitude upper bound (linear breakpoints for costs in [−M, M], M constant) only says *some* growth is necessary; it does not distinguish these scenarios.

**A precedent for porting into a rigid setting.** Gajjar–Radhakrishnan (arXiv:1811.05115) re-engineered the MS construction under a *planarity* constraint — less topological freedom, same bounds. Their paper is the closest existing example of "redo the construction where the design surface is constrained" and is freely available; worth mining for how they compensated for lost freedom before attempting the fully rigid (numbers-only) knapsack version.

## Postscript (2026-07-13): the checklist was run — and the answer voids §5's threat scenario

Carstensen's paper arrived and was verified the same day ([CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md)). Neither the hope nor the threat scenario was right, and the §5 capacity-coupling speculation was wrong in an instructive way (preserved per repo convention): her construction has **no levels at all** — a one-shot binary encoding builds the 2ⁿ-slope envelope inside a min-cut problem, and constraint *aggregation* (not capacity coupling) transports it into knapsack format at bit-length O(m). The MS machinery below is therefore **unnecessary for the base knapsack result**; it remains the relevant toolkit for the 2^Ω(m)-breakpoints upgrade (Carstensen's own open question (2)), for Subset Sum feasibility, and for k-SUM.

## 6. Reading checklist for Carstensen 1983 (when the ILL copy arrives)

1. **Level structure** of her parametric-knapsack construction: how many levels, what branching per level (does 2^Ω(√n) come from ~√n levels of constant branching, or another shape?).
2. **Coefficient growth per level**: fixed factor vs squaring — this single fact decides between "bookkeeping" and "new idea" (§5).
3. **The multiplication mechanism**: exactly how capacity coupling converts a coarse choice into a re-indexed fine envelope.
4. **Which data are parametric**: profits affine in λ (fits the convex-value-function requirement of Mulmuley Thm 3.3, already verified) or weights/capacity (does not obviously fit).
5. **Breakpoint coordinates**: are they rationals of controlled height, or do they blow up independently of the data coefficients (both enter β, per Def. 3.1)?
6. Whether her 1987 ORSA/TIMS "Parametric cost shortest chain" paper adds anything to the 1983 versions (MS cite all three).

## Payoff restated

If the hardening works — φ_knapsack(n, poly(n)) = 2^Ω(n^δ) — then by Mulmuley's Theorem 3.3 (as restated by MS Thm 1.1): exact decision knapsack has no o(n^{δ/2})-time algorithm with 2^{o(n^{δ/2})} processors in the PRAM model without bit operations, even at poly bitlengths — while ε-approximate knapsack ∈ SP (Ibarra–Kim). The FPTAS-vs-exact split, unconditional, inside an algebraic model. Same shape as Mulmuley's maxflow bound; via the Corollary-1.5 pattern it would propagate to other budget-constrained problems.
