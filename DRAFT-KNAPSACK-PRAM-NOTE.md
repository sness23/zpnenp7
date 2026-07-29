# DRAFT — An unconditional lower bound for exact knapsack in the PRAM model without bit operations

> **Superseded as presentation of record by [MERGED-NOTE.md](MERGED-NOTE.md)** (2026-07-26), which presents both theorems in one document. This file keeps the discovery-order detail and full verification trail for Theorem A.

*Working draft, 2026-07-19. Status: all ingredients verified against primary sources; novelty sweep completed (see §6). 2026-07-23: the Thm 3.3 application is now **proof-audited**, not just statement-level — see [AUDIT-MULMULEY-THM33.md](AUDIT-MULMULEY-THM33.md) (the proof consumes only the Def-3.1/homogeneity/integrality interface, each ingredient at an identified step). Not yet checked by a human expert.*

## Abstract

Combining two results that have coexisted in the literature since 1999 — Carstensen's 1983 parametric knapsack construction (Corollary 3 of her *Math. Programming* paper) and Mulmuley's 1999 parametric-complexity transfer theorem (Theorem 3.3 of the "no bit operations" paper, which cites Carstensen's paper for a different construction) — yields, after an elementary bitsize verification that appears nowhere in the literature: **the decision version of the 0/1 knapsack problem cannot be solved in the PRAM model without bit operations in o(m^{1/4}) time using 2^{o(m^{1/4})} processors, even when all numeric parameters are integers of bitlength O(m)** (m = number of items). By Mulmuley's Corollary 3.4 the same holds for additive approximation, while ε-multiplicative approximation is in SP by Ibarra–Kim (as noted by Mulmuley himself). This places knapsack's FPTAS-vs-exact split unconditionally inside an algebraic model of computation.

## 1. The two ingredients

**Ingredient A (Carstensen 1983, Cor. 3).** For every n there is a parametric-cost knapsack problem — m = ½(9n²−7n) binary variables, one inequality constraint wx ≤ W₀ with positive integer weights, profits affine in λ and positive on (−2ⁿ, 2ⁿ) — whose optimal-value curve has 2ⁿ−1 breakpoints.

**Ingredient B (Mulmuley 1999, Thm. 3.3).** For any homogeneous optimization problem with parametric complexity φ(n, β(n)), the decision version cannot be solved in the PRAM model without bit operations in √(log φ)/b time with 2^{√(log φ)/b} processors, even with all numeric parameters restricted to integers of bitlength ≤ aβ(n).

The bridge is the claim φ_knapsack(Θ(m), O(m)) = 2^{Ω(√m)} — i.e., that Carstensen's parametrization has bitsize O(m) under Mulmuley's Definition 3.1, which counts **both** the coefficients of the linear parameter functions **and the coordinates of the breakpoints** (rationals measured as numerator-bits + denominator-bits).

## 2. The construction, restated with bitsize accounting

Carstensen's chain (all verified against the paper, pp. 68–73):

1. **Envelope**: min-cut on K_n plus source/sink; costs c_sj = 2^{j−1}λ, c_jt = 0, c_ij = −2^{i+j−3}. Cut cost = mλ − ½m(2ⁿ−m−1) for m = Σ_{j∈T′}2^{j−1}; binary encoding sweeps every slope m ∈ {0,…,2ⁿ−1}; cut m optimal exactly on (2^{n−1}−m−1, 2^{n−1}−m). ⇒ 2ⁿ−1 breakpoints **at consecutive integer coordinates**, |λ| < 2^{n−1}.
2. **0-1 form** (her Lemma 4 / Thm. 3): variables π_i, u_ij with the four inequalities π_i−π_j ≤ u_ij ≤ π_i+π_j, π_j−π_i ≤ u_ij ≤ 2−(π_i+π_j); cost-preserving bijection with cuts.
3. **Equality form** (Cor. 1): slacks in {0,1,2} split into binary pairs; m = ½(9n²−7n) variables.
4. **Aggregation** (Cor. 2, via Rosenberg): multipliers 4^{i−1} collapse the system to one equality wx = W₀ with **integer weights ≤ 4^m** and integer W₀ ≤ 2^{O(m)}. Costs are untouched by aggregation: slopes ≤ 2^{n−1}, intercepts ≤ 2^{2n−3} in magnitude (zero on slacks).
5. **Positivization** (Cor. 3): v′(λ) = v(λ) + Mw. See §3 for the integral bookkeeping. Optimal solutions of the *inequality*-constrained problem stay on wx = W₀; the curve translates by the constant MW₀; breakpoints unchanged.

**Bitsize ledger** (Def. 3.1 quantities): weights 2m bits; W₀ = O(m) bits; profit slopes O(n) = O(√m) bits (the shift Mw is λ-constant, so slopes are untouched); profit intercepts O(m) bits; breakpoint coordinates: integers of O(√m) bits; interval endpoints ±2ⁿ: O(√m) bits. **β(P) = O(m); ρ(P) = 2ⁿ−1 ≥ 2^{√(2m/9)} − 1.**

## 3. The M-bookkeeping lemma (the one gap in her Cor. 3 proof, closed)

Her proof takes M = L/(W₀−C), not necessarily integral. Fix: with C = max{wx : wx < W₀, x ∈ {0,1}^m} and L = max_{|λ|≤2ⁿ} [max_{wx≤W₀} v(λ)x − min_{wx=W₀} v(λ)x], set

> **M := max( ⌈L/(W₀−C)⌉, max_i max_{|λ|≤2ⁿ} |v_i(λ)| ) + 1** — an integer ≤ 2^{O(n)}·poly(m).

Then (i) W₀ − C ≥ 1 by integrality of w; (ii) for any feasible x′ with wx′ < W₀ and any x with wx = W₀: v′(λ)x − v′(λ)x′ = v(λ)(x−x′) + M(W₀−wx′) ≥ −L + M(W₀−C) > 0, so all optima lie on the slice wx = W₀ (this needs the slice to be nonempty, which her construction guarantees — the aggregated system is feasible); (iii) every w_i ≥ 1 (her Claim, p. 73: no w_i = 0 exists after complementation), so v′_i(λ) = v_i(λ) + Mw_i ≥ M − max|v_i(λ)| > 0: positivity; (iv) on the slice, v′(λ)x = v(λ)x + MW₀, a λ-independent shift ⇒ exactly the same 2ⁿ−1 breakpoints. Magnitudes stay ≤ 2^{O(m)}. ∎

## 4. Fit with Mulmuley's Definition 3.1 (all four conditions, verified against his §3.1)

1. Nonnumeric input part constant in λ ✓ (fixed item set).
2. Number of numeric parameters constant, Θ(m) ✓ (m weights, m profit functions, W₀).
3. Every numeric parameter linear in λ with rational coefficients, **satisfying the problem's required constraints throughout the interval** ✓ — this is exactly what Cor. 3's positivity buys (mirroring Mulmuley's own maxflow example, where capacities must stay nonnegative); weights are constant = linear.
4. Value graph piecewise linear, convex (maximization) ✓ — max of 2^m linear functions.

Homogeneity ✓: scaling profits, weights, and W₀ by α > 0 leaves the feasible set unchanged and scales the optimum by α; F is well-defined for real profits. Decision version = threshold form "is F(I) ≥ w?" — Mulmuley's format exactly.

## 5. Main statement

> **Theorem.** φ_knapsack(Θ(m), O(m)) ≥ 2^{√(2m/9)} − 1. Consequently (Mulmuley Thm. 3.3), there is a constant b such that the decision version of 0/1 knapsack cannot be solved in the PRAM model without bit operations in m^{1/4}/b time using 2^{m^{1/4}/b} processors, even when every numeric parameter is an integer of bitlength O(m). By Cor. 3.4 the same holds for approximating the optimum within additive error < ½. In contrast, the ε-multiplicative approximation version is in SP (Ibarra–Kim; stated by Mulmuley, §1.3).

Remarks: (a) the additive-vs-multiplicative asymmetry is not a contradiction — the optima are exponentially large; (b) knapsack is the first natural NP-hard problem slotted into this framework — Mulmuley's own examples (maxflow, mincost flow, combinatorial LP) are all in SP, where the point was P-vs-NC; here the point is exact-vs-approximate; (c) Carstensen's closing remark (p. 74) is the parametric shadow of the same split: a pointwise FPTAS must be invoked ≥ 2ⁿ times to trace the curve.

## 6. Novelty status (sweep of 2026-07-16/19)

Semantic Scholar citation intersection: exactly nine works cite both Carstensen 1983 and Mulmuley (1999 or the 1997 extended abstract). All nine checked: the 2025 linear-parametric survey (arXiv:2501.11544), Hrubeš–Yehudayoff *Shadows of Newton Polytopes* (CCC 2021), Aissi–McCormick–Queyranne (IPCO 2020, arXiv:1911.11847), Gajjar–Radhakrishnan (2018), the 2014/2015 multicriteria-mincut algorithms papers (same group as IPCO 2020; upper-bounds work), Grochow's *Unifying Known Lower Bounds via GCT* (2013), Mulmuley–Shah (2000), Mulmuley 1999 itself, and Grochow's CSC 2429 scribe notes (Toronto, 2014). **None states any knapsack lower bound in the model** (grep-verified where full text was obtainable, which was all but the two mincut-algorithms papers — cleared as upper-bounds work by the same authors as the checked IPCO 2020 paper).

The closest prior art is Hrubeš–Yehudayoff: their Theorem 1.4 (σ(P)/2 ≤ β(P) ≤ σ(P)−1) formalizes the breakpoints-are-shadow-vertices dictionary, and they discuss Mulmuley's model — but their footnotes 2 and 3 say explicitly that they *avoid* the bitsize parameter ("There is a technical issue of bit-lengths which we avoid"; "Mulmuley's result has an additional parameter representing bit size of the input, whereas we have no such thing"), and knapsack does not appear in the paper. The bitsize accounting is precisely this note's contribution.

Striking historical fact: Mulmuley 1999 cites Carstensen's journal paper ([7]) — for her *maxflow* construction (his Thm. 3.5(3)) — and mentions knapsack once, on the easy side (ε-approx ∈ SP). Corollary 3 of the paper he cited contains the knapsack construction; the two results sat in one bibliography for 27 years.

> **Update 2026-07-21: §7 is done** — see [ART-N-BITSIZE.md](ART-N-BITSIZE.md). The ART_n accounting goes through even more cleanly than knapsack's (no constraints to maintain), giving φ_SqOpt(Θ(n), O(n)) = 2ⁿ−1 *exactly* and an unconditional √n bound — plus the structural explanation of the √-barrier (quadratic-linearization cost), which sharpens what remains open for knapsack itself.

## 7. Follow-on (the new successor problem)

Hrubeš–Yehudayoff's ART_n polytope — conv{(a,b) ∈ {0,1}^{3n} : bin(b) = bin(a)²} — has shadow complexity 2ⁿ in ambient dimension N = 3n (their Remark 3.8), beating the √-barrier that both Carstensen's construction and their COR_n (2^√N) hit. It is the same parabola pattern (project to (bin(a), bin(a)²)) with the quadratic *computed into the feasible set* rather than into the costs. Doing for ART_n what this note does for knapsack — the bitsize accounting plus the Def. 3.1 fit for the associated optimization problem — would give a problem with an **m^{1/2}-type unconditional bound** in the model, the strongest this method can produce. Their projection weights are powers of 2 (poly bitsize), so the same "natively poly-bitsize" phenomenon plausibly recurs; the nontrivial part is formulating the ART optimization problem as a homogeneous problem with constraints maintained along the parametrization. This subsumes Carstensen's 1983 open question (2) in the shadow language.

## Sources

All primary: carstensen1983.pdf, mulmuley1999.pdf, mulmuley-shah-path.pdf, shah-thesis.pdf, shadows2021.pdf, grochow2013.pdf, aissi2019.pdf, csc2429-lec8.pdf (all archived locally and in the vault's `papers/`; none tracked in git — see .gitignore).
