# Deep dive — Mulmuley 1999, Carstensen 1983, and the one-lemma question

The primary-source verification work behind Thread 5, in full. This is the part of the investigation that went beyond survey-reading into checking actual paper texts.

## 1. Mulmuley 1999, from the full text

Source: K. Mulmuley, "Lower Bounds in a Parallel Model without Bit Operations," *SIAM J. Comput.* 28(4):1460–1509 (1999). Free mirror found at `https://brunoloff.wordpress.com/wp-content/uploads/2015/02/mulmuley.pdf`; text extracted and grepped.

### The model

PRAMs whose registers hold integers; operations +, −, ×, comparisons; **no bit operations**; unit-cost. Encompasses virtually all known parallel algorithms for weighted combinatorial optimization. Two relevant classes:

- **SP** (strongly polynomial): sequential, no bit ops, running time polynomial in the *number* of integer parameters, intermediate bitsizes polynomial in input bitlength.
- The headline result: maxflow (P-complete) is not solvable in polylog time with poly processors in this model — "P ≠ NC without bit operations." The flip papers cite this as GCT's prototype.

### The plot twist: knapsack is mentioned once — on the easy side

Grep result: the only knapsack occurrence is in the list of problems in **SP**:

> "...network flow problems such as min-cost flow and max-flow, minimum-weight matching, combinatorial linear programming [47], ε-approximate knapsack problem [20], 3/2-approximate traveling salesman problem [9]..."

where [20] = **Ibarra–Kim**, "Approximation algorithms for certain scheduling problems," *Math. Oper. Res.* 3 (1978) 197–204. So the *approximate* knapsack is provably easy in this world, and **Mulmuley never claims a knapsack lower bound**. (An earlier claim picked up from a search summary — "it has been proven that knapsack cannot be solved in Mulmuley's model" — could not be confirmed in any primary text and was retracted in the vault.)

### Theorem 3.3, verbatim

> **Theorem 3.3.** Fix a homogeneous optimization problem. Let φ(n, β(n)) be its parametric complexity for input cardinality n and bitsize β(n). Then there exists a large enough constant b such that the decision version of the problem cannot be solved in the PRAM model without bit operations in √(log φ(n, β(n)))/b time using 2^{√(log φ(n,β(n)))/b} processors; this is so even if we restrict every numeric parameter in the input to be an integer with bitlength at most aβ(n) for a large enough constant a.

Supporting definitions (§3.1):
- **Linear parameterization** (Def. 3.1): numeric parameters are linear functions of λ over an interval; the optimal-value graph must be **piecewise linear and convex** (concave for minimization). The **bitsize β(P)** is the max over bitsizes of (i) the coefficients of the linear functions *and* (ii) **the coordinates of the breakpoints** of the value graph. The breakpoint count is ρ(P).
- **Parametric complexity** φ(n, β(n)) = max ρ(P) over parameterizations of bitsize β(n) (Def. 3.2).
- **Homogeneity**: scaling all numeric parameters by α > 0 scales the optimum by α.
- **Corollary 3.4**: the lower bound extends to *additive* approximation (error < 1/2).
- **Theorem 3.5** (worked instances): combinatorial LP φ(n, O(n)) = 2^Ω(n) (Murty); mincost flow φ(n, O(n)) = 2^Ω(n) (Zadeh); maxflow φ(n, O(n²)) = 2^Ω(n) (Carstensen; Mulmuley gives a simpler proof in §3.2).
- Historical note from §1.4: parametric complexity ≈ max pivots of the simplex method under the **Gass–Saaty rule**; the exponential examples descend from Klee–Minty via Goldfarb, Murty, Zadeh, Carstensen.

### Knapsack fits the framework (checked)

For 0/1 knapsack, max{c(λ)ᵀx : wᵀx ≤ K, x ∈ {0,1}ⁿ} with profits affine in λ:
- **Homogeneous** ✓ — scaling profits, weights, *and* capacity by α leaves feasibility unchanged and scales the optimum by α.
- **Convex value function** ✓ — F(λ) is a maximum of finitely many linear functions (one per feasible packing), hence piecewise linear and convex, exactly as Def. 3.1(4) requires.

So the *only* missing hypothesis is quantitative: exponential φ at polynomial bitsize.

## 2. Carstensen 1983

**Person and provenance**: Patricia J. Carstensen, PhD, University of Michigan, 1983, *The Complexity of Some Problems in Parametric Linear and Combinatorial Programming*; advisor **Katta G. Murty** — whose own 1980 parametric-LP exponential construction is Theorem 3.5(1) in Mulmuley's paper. Student extended advisor's result to network and integer problems.

**Access saga**:
- The thesis is digitized on UM's Deep Blue (handle 2027.42/159350) but the PDF is **restricted to UM users**. The filename `8314249.pdf` leaks the **ProQuest/UMI order number: 8314249**.
- **The knapsack results are in the journal paper**, not only the thesis: "Complexity of some parametric integer and network programming problems," *Mathematical Programming* 26(1):64–75 (1983), DOI 10.1007/BF02591893. Springer paywall; a 12-page article any university library or ILL can supply. **This is the blocking document.**

**Her results** (extracted from the 2025 linear-parametric-optimization survey, arXiv:2501.11544 §4.5.1, full text grepped):
- Parametric knapsack: optimal-solution-set cardinality (≈ breakpoints) **can be exponential in the number of items**, even with Λ a compact interval in ℝ₊ and all cost coefficients positive. Journal abstract's headline: breakpoints **2^Ω(√n)** for an NP-hard 0-1 programming problem (and a network problem).
- **Upper bound**: for any single-parametric binary integer program with integer cost coefficients in [−M, M], M constant, breakpoints are **linear in n**. Hence the exponential construction *requires coefficients of growing magnitude* — consistent with poly-bitsize (e.g. power-of-2) data, but this is exactly the unverified detail.
- Her parametric mincut construction used *negative* capacities (Mulmuley §3.2 gives the stronger nonnegative version) — evidence that her constructions sometimes needed repair to fit clean hypotheses.

## 3. The bitsize-hardening precedent (the decisive framing)

From Gajjar–Radhakrishnan, "Parametric Shortest Paths in Planar Graphs" (arXiv:1811.05115), full text grepped:

> "Carstensen [Car83a, Car83b] showed that **φ(n, ∞) = n^Ω(log n)**; her result was simplified and extended by Mulmuley & Shah [MS01], who showed that **φ(n, O((log n)³)) = n^Ω(log n)**."

That is: **Carstensen's constructions were bitsize-oblivious** — for shortest path she proved the φ(n, **∞**) statement, and controlling bitsize was a *separate, publishable contribution* (Mulmuley–Shah, CCC 2000 / JCSS 2001 — full text since obtained and the technique extracted in [TECHNIQUE-MULMULEY-SHAH.md](TECHNIQUE-MULMULEY-SHAH.md)), later extended to planar graphs by Gajjar–Radhakrishnan (2018+), who derive an explicit PRAM corollary (Claim 4: an explicit family of planar graphs with O(log³n)-bit weights on which any PRAM without bit operations with n^α processors needs Ω(log n) steps), plus a Weighted Graph Matching corollary. Her knapsack construction has never received this treatment.

Corroborating that bitsize-hardening is genuinely nontrivial: Disser et al., "Exponential Lower Bounds for Many Pivot Rules for the Simplex Method" (arXiv:2403.04886) — modern exponential-shadow constructions, **no citation of Carstensen** — explicitly admit "the coefficients of inequalities defining the resulting polytope may blow up in size" and leave poly-bitsize versions open.

## 4. Geometric dictionary

- Breakpoints of parametric knapsack = **vertices of the 2D shadow** (projection by the two profit vectors) of the *integer hull* of {x ∈ {0,1}ⁿ : wᵀx ≤ K} — the same "shadow size" quantity from simplex theory (Gass–Saaty shadow rule; Borgwardt; smoothed analysis).
- **Unconstrained case is a zonogon**: {(a(S), b(S)) : S ⊆ [n]} has convex hull = the zonotope of the vectors (aᵢ, bᵢ), with ≤ 2n vertices. So breakpoints ≤ n without the budget constraint: *the knapsack constraint is what carves exponential shadows.*
- **Pareto ≠ supported**: the classic pᵢ = wᵢ = 2ⁱ instance makes all 2ⁿ solutions Pareto-optimal at poly bitsize (Röglin's smoothed-analysis notes, arXiv:2010.11064) — but the points are collinear and the hull-vertex count is trivial. Exponential Pareto sets are cheap; exponential shadows are not.
- Also ruled out as a shortcut: cardinality-constrained parametric selection ("sum of top-k of n lines") is a k-level of a line arrangement — polynomial complexity — so general weights are essential too.

## 5. Where this leaves the question

**Open problem (fully scoped)**: *Do a Mulmuley–Shah hardening for Carstensen's parametric knapsack construction.*

1. Obtain her journal paper (the blocking item) for the construction idea.
2. Re-engineer the coefficients to integral, poly-bitsize (power-of-2-style) data, checking that breakpoint coordinates also stay poly-bitsize (Def. 3.1 counts them).
3. Plug into Theorem 3.3. With φ_knapsack(n, poly(n)) = 2^Ω(√n), the theorem yields an unconditional ~n^{1/4}-time lower bound (against 2^{n^{1/4}} processors) in the PRAM model without bit operations, at poly input bitlengths.

Payoff if it works: exact decision knapsack is unconditionally hard in the model while ε-approximate knapsack is provably easy (SP) — **knapsack's FPTAS-vs-exact split, reproduced unconditionally inside an algebraic model** — plus a genuine "GCT-adjacent machinery reaches a Subset Sum relative" theorem. If instead breakpoints provably collapse at poly bitsize, knapsack joins global mincut (Mulmuley §3.3) on the tame side and the FPTAS structure gets a parametric explanation. Either branch is interesting.
