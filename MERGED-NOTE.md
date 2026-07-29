# Two unconditional lower bounds in the PRAM model without bit operations, from a 1983 construction and a 2021 polytope

*Consolidated paper-style draft, 2026-07-26. Supersedes DRAFT-KNAPSACK-PRAM-NOTE.md and ART-N-BITSIZE.md as the presentation of record (those files keep the discovery-order detail and the full verification trails). Status: every ingredient verified against primary-source full texts; Mulmuley's proof audited (AUDIT-MULMULEY-THM33.md); novelty sweep complete; awaiting one human expert pass.*

## Abstract

We observe that two known results combine, after an elementary but previously unrecorded bitsize verification, into unconditional lower bounds in Mulmuley's PRAM model without bit operations:

- **Theorem A (knapsack).** The decision version of 0/1 knapsack cannot be solved in o(m^{1/4}) time with 2^{o(m^{1/4})} processors, even with all numeric parameters integers of bitlength O(m). The construction is Carstensen's (1983, Corollary 3); the transfer theorem is Mulmuley's (1999, Theorem 3.3) — which cites Carstensen's paper for a different result. By Mulmuley's Corollary 3.4 the bound extends to additive approximation, while ε-multiplicative approximation is in SP (Ibarra–Kim): the FPTAS-vs-exact split, unconditional, inside an algebraic model.
- **Theorem B (SqOpt).** For linear optimization over the vertices of the Hrubeš–Yehudayoff polytope ART_n = conv{(a,b) ∈ {0,1}^{3n} : bin(b) = bin(a)²}, the decision version cannot be solved in o(√n) time with 2^{o(√n)} processors at O(n)-bit integer weights. Here the parametric complexity is 2ⁿ−1 *exactly* — the maximum any n-parametrization admits — so the bound realizes the method's ceiling rate.

The contrast explains a structural phenomenon: the √ separating the two rates is precisely the cost of *linearizing one quadratic* over 0/1 variables. Parabola-type breakpoint constructions need a quadratic form; writing it with linear constraints costs Θ(n²) McCormick variables (the pattern already in Carstensen's own Lemma 4), while ART_n computes the square into the feasible set and pays nothing.

## 1. Model and transfer theorem

The PRAM model without bit operations [Mulmuley 1999]: registers hold integers; +, −, ×, comparisons, indirect addressing at unit cost; no bit extraction; memory pointers may not depend on numeric inputs. It encompasses virtually all known parallel algorithms for weighted combinatorial optimization (network flows, matchings, combinatorial LP, sorting, ...).

A **linear parametrization** P of cardinality n (Def. 3.1 there): inputs I(λ) for λ in an interval, nonnumeric part fixed, the n numeric parameters linear in λ with rational coefficients, respecting any constraints of the problem (e.g., nonnegativity), with the optimum-value graph G(P) piecewise linear and convex (concave for minimization). Its **bitsize β(P)** is the maximum bitsize among (i) the coefficients of those linear functions and (ii) **the coordinates of the vertices of G(P)** — the breakpoints. ρ(P) = number of segments; φ(n, β(n)) = max ρ over parametrizations of the given cardinality and bitsize. The problem must be **homogeneous** (scaling all numeric parameters by α > 0 scales the optimum by α) and integral-valued on integral inputs.

> **Transfer theorem** (Mulmuley Thm. 3.3; proof audited — it consumes exactly the interface above, nothing else): the decision version cannot be solved in √(log φ(n, β(n)))/b time with 2^{√(log φ(n,β(n)))/b} processors, even with all numeric parameters integers of bitlength ≤ aβ(n). Cor. 3.4: additive approximation < ½ is equally hard. (For the *linear* PRAM there is additionally the trade-off form log φ/(b log p) with p processors, Thm. 4.1; the full model gets the √ form only, Thm. 5.7.)

An intrinsic ceiling worth recording (from the audit): ρ ≤ 4·2^{2β}, i.e., **breakpoint coordinates must carry ≥ (log ρ)/2 − 1 bits** — a parametrization with 2^Ω(n) breakpoints *requires* Ω(n)-bit breakpoint coordinates. Both constructions below sit at or near this floor.

## 2. Theorem A: knapsack

**Construction** (Carstensen 1983, verified against the full text; details in CARSTENSEN-1983-VERIFIED.md):

1. Min-cut on K_n + source/sink with costs c_sj = 2^{j−1}λ, c_jt = 0, c_ij = −2^{i+j−3}: the 2ⁿ cuts sweep every slope m = Σ_{j∈T′}2^{j−1} ∈ {0,…,2ⁿ−1} with quadratic intercepts −½m(2ⁿ−m−1); cut m is optimal exactly on (2^{n−1}−m−1, 2^{n−1}−m). **2ⁿ−1 breakpoints at consecutive integers.**
2. Cost-preserving 0/1 formulation (variables π_i, u_ij with McCormick-type inequalities), slack-splitting to equality form: m = ½(9n²−7n) binary variables.
3. Rosenberg aggregation (multipliers 4^{i−1}): one equality wx = W₀, integer weights ≤ 4^m.
4. Positivization v′(λ) = v(λ) + Mw. Integral bookkeeping (closing the one gap in her proof): take integer M := max(⌈L/(W₀−C)⌉, max_i max_{|λ|≤2ⁿ}|v_i(λ)|) + 1 with C = max{wx : wx < W₀}, L = the cost-range constant; then W₀−C ≥ 1, all optima of the *inequality*-constrained problem lie on the slice wx = W₀, all costs are positive on (−2ⁿ, 2ⁿ), and the value curve translates by the constant MW₀ — breakpoints preserved exactly.

**Ledger**: weights 2m bits; intercepts O(m) bits; slopes and breakpoint coordinates O(√m) bits (integers < 2ⁿ). Hence

> **φ_knapsack(Θ(m), O(m)) ≥ 2^{√(2m/9)} − 1**, and by the transfer theorem: **no o(m^{1/4})-time, 2^{o(m^{1/4})}-processor algorithm for decision knapsack at O(m)-bit integer inputs; additive approximation likewise.** Multiplicative ε-approximation ∈ SP (Ibarra–Kim; Mulmuley §1.3 lists it on the easy side).

Definition 3.1's four conditions are met — notably condition 3 (constraints maintained along the parametrization) is exactly what Carstensen's positivity supplies, and homogeneity holds since scaling profits, weights, and W₀ together fixes the feasible set and scales the optimum.

## 3. Theorem B: SqOpt

**Problem.** ART_n's vertex set is V = {v_k = (bits(k), bits(k²)) : 0 ≤ k < 2ⁿ} ⊂ {0,1}^{3n} [Hrubeš–Yehudayoff 2021, Rem. 3.8]. SqOpt: given w ∈ Z^{3n}, compute max_k ⟨w, v_k⟩; decision version by threshold. Nonnumeric data: n. Homogeneous trivially (fixed feasible set, linear objective); no constraints on the data, so Def. 3.1(3) is vacuous; the value graph is a maximum of 2ⁿ linear functions.

**Parametrization.** w¹_{a,i} = 2^i, w⁰_{b,i} = −2^i, all else 0, so ⟨w(λ), v_k⟩ = kλ − k², on [−1, 2^{n+1}−1].

**Envelope lemma.** kλ − k² ≥ jλ − j² ⟺ λ ≥ k+j (j < k), λ ≤ k+j (j > k); tightest at j = k∓1, so line k is optimal exactly on [2k−1, 2k+1]. Hence 2ⁿ−1 breakpoints at the odd integers, F(2k+1) = k²+k; incidentally each v_k is uniquely optimal at λ = 2k, reproving that all 2ⁿ points are vertices (σ(ART_n) = 2ⁿ).

**Ledger**: all coefficients, breakpoints, values, and endpoints are integers of O(n) bits. Since ρ ≤ #vertices − 1 always:

> **φ_SqOpt(Θ(n), O(n)) = 2ⁿ − 1 exactly** — parametric complexity exponential in the input cardinality at linear bitsize, meeting both the vertex-count ceiling and (up to constants) the breakpoint-bitsize floor. By the transfer theorem: **no o(√n)-time, 2^{o(√n)}-processor algorithm for SqOpt's decision version at O(n)-bit integer weights.**

Rate context: Mulmuley's own instances (maxflow, mincost flow via Carstensen/Zadeh) have φ = 2^Ω(k) in *nodes* but Θ(k²) numeric parameters — N^{1/4}-type in parameter count. SqOpt achieves the method's ceiling √N. (Whether Murty's 1980 combinatorial-LP construction already achieved a comparable parameter-count rate depends on his matrix's density — unresolved pending the paywalled original; we therefore claim "maximum rate with the simplest proof," not priority at that rate.)

## 4. The √-barrier is the price of linearizing a quadratic

Every known parabola-type envelope (Carstensen's cuts; Hrubeš–Yehudayoff's COR_n; §3 above) pairs slopes k with intercepts −Θ(k²). Realizing slope-set {0,…,2ⁿ−1} needs n binary degrees of freedom; realizing the quadratic intercepts needs the products a_i a_j. The two routes:

- **Constraint route** (Carstensen, COR_n): encode products as variables (u_ij = a_i a_j — her Lemma 4 *is* the McCormick linearization) — Θ(n²) variables for 2ⁿ breakpoints ⇒ 2^Θ(√m). Aggregating back to a single knapsack constraint (her Cor. 2) keeps the rate.
- **Feasible-set route** (ART_n): let the vertex itself carry bits(k²) — the quadratic is computed *into the polytope*, 3n coordinates suffice ⇒ 2^Θ(m).

So Carstensen's 1983 open question (2) — a^m breakpoints for m-variable 0-1 problems — splits by formulation: **yes** for optimization over explicit 0-1 families (SqOpt), **open** for inequality-constrained 0-1 programs and in particular for knapsack, where the linearization overhead is intrinsic to all known routes. The sharpened question:

> **Is φ_knapsack(m, poly(m)) = 2^{Ω(m)}?** (Would lift Theorem A to √m.) The audit's bitsize floor imposes no obstruction (Ω(m)-bit breakpoint coordinates are permitted at poly bitsize); no construction and no sub-2^m upper bound are known.

## 5. Discussion

- **Historical remark.** Mulmuley 1999 cites Carstensen's paper ([7], for maxflow) and lists knapsack once — on the easy side (ε-approx ∈ SP). Corollary 3 of the cited paper contains the hard-side construction; the halves sat in one bibliography for 27 years. Hrubeš–Yehudayoff came closest (their Thm. 1.4: σ/2 ≤ β ≤ σ−1 formalizes breakpoints-as-shadow-vertices, and they discuss Mulmuley's model) but state twice that they avoid the bitsize parameter — which the audit shows is ignorable only in the *arithmetic* regime, where running time may not depend on bitlengths at all. The accounting here is exactly the non-ignorable part.
- **Novelty status.** Citation-intersection sweep (Semantic Scholar): nine works cite both Carstensen 1983 and Mulmuley 1999/1997; all checked; none states either theorem. Web sweeps find no post-2021 work running the HY→Mulmuley connection. One expert pass remains the gate before any public claim.
- **Interpretation.** Theorem A gives the first natural NP-hard problem slotted into Mulmuley's parametric framework — his examples were all P-easy, making P-vs-NC the point; here the point is exact-vs-approximate (Carstensen's own closing remark — an ε-accurate heuristic must run 2ⁿ times to trace the curve — is the parametric shadow of the same split). Theorem B's SqOpt is an "easy circuit, hard hull" statement: the graph of squaring is generated by a constant-size formula yet is parametrically maximal — the VP/VNP-adjacent motif (coefficient extraction, τ-conjecture) surfacing in an unconditional setting.
- **Open problems.** (1) φ_knapsack(m, poly(m)) vs 2^{Ω(m)} (§4). (2) Murty-1980 density (priority phrasing only). (3) A threshold reformulation putting decision Subset Sum (feasibility, not optimization) into the homogeneous framework. (4) k-SUM analogues; whether the Pellissier–Seiller semantic framework absorbs these statements. (5) QMA/#BQP-style questions and the GCT-side threads are catalogued in OPEN-PROBLEMS.md.

## References

Primary sources, all full-text-verified: Carstensen, Math. Prog. 26:64–75 (1983) · Mulmuley, SIAM J. Comput. 28(4):1460–1509 (1999) · Mulmuley–Shah, JCSS 63(2):253–267 (2001) · Shah, PhD thesis, U. Chicago · Hrubeš–Yehudayoff, CCC 2021 / Israel J. Math. (2023) · Ibarra–Kim, JACM 22:463–468 (1975) and Math. Oper. Res. 3:197–204 (1978) · Rosenberg, Discrete Math. 10:325–341 (1974) · Murty, Math. Prog. 19:213–219 (1980, *not yet obtained*) · Gajjar–Radhakrishnan, arXiv:1811.05115 · survey arXiv:2501.11544. Full annotated list: BIBLIOGRAPHY.md.
