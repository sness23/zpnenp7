# Carstensen 1983, verified — the "one lemma" was already in her paper

**The blocking document is unblocked.** Full text of Carstensen, *Complexity of some parametric integer and network programming problems*, Math. Programming 26:64–75 (1983), obtained 2026-07-13 (archived: `carstensen1983.pdf` here and in the vault's `papers/`). The construction was read in full and the key formulas verified visually against the PDF (the OCR mangles exponents; journal pp. 68–69 and 72–73 are the load-bearing pages).

**Headline: the bitsize-hardening that open problem #1 asked for is essentially already in her Corollary 3.** Unlike her shortest-path result (which was genuinely bitsize-oblivious and needed Mulmuley–Shah), her parametric *knapsack* construction is natively poly-bitsize: integral data of bit-length O(m) in the number of variables m, with integer breakpoint coordinates of bit-length O(√m). Modulo a careful write-up (caveats below), combining her Corollary 3 with Mulmuley's Theorem 3.3 yields the unconditional lower bound directly.

## The construction chain (with exact data)

**Step 1 — the min-cut envelope (§2, Definition + Lemma 3 + Theorem 2).** G_n = complete graph on numbered nodes 1..n, plus source s and sink t connected to every numbered node. Costs:

> c_{sj}(λ) = 2^{j−1}·λ  (source arcs — slopes are powers of 2)
> c_{jt}(λ) = 0   (sink arcs)
> c_{ij}(λ) = −2^{i+j−3}  (lines between numbered nodes i < j)

Cut cost (her Eq. 2, verified): c(S;T)(λ) = (Σ_{j∈T′} 2^{j−1})λ − ½(Σ_{i∈S′} 2^{i−1})(Σ_{j∈T′} 2^{j−1}). Writing m = Σ_{j∈T′} 2^{j−1}: **binary encoding makes the 2ⁿ cuts sweep every integer slope m ∈ {0,…,2ⁿ−1}**, with concave quadratic intercepts −½m(2ⁿ−m−1). Cut m is optimal exactly on (2^{n−1}−m−1, 2^{n−1}−m), so the value curve has **2ⁿ−1 breakpoints at consecutive integers** (Theorem 2). This is the same "envelope of lines with all distinct slopes, quadratic intercepts" pattern as Mulmuley–Shah's initializer gadget — but realized in one shot by binary encoding, with no recursion at all.

**Step 2 — cut → 0-1 program (Lemma 4, Theorem 3).** Variables π_i (side of node i) and u_ij (edge cut indicators), with inequalities π_i − π_j ≤ u_ij ≤ π_i + π_j and π_j − π_i ≤ u_ij ≤ 2 − (π_i + π_j) (upper bounds needed because of the negative costs). ½n(n+1) variables, cost-preserving bijection with cuts ⇒ same curve, 2ⁿ−1 breakpoints.

**Step 3 — equality form (Corollary 1).** Slack variables (each in {0,1,2}, split into two binaries): m = ½(9n²−7n) variables total.

**Step 4 — aggregation to a single knapsack equality (Corollary 2).** Rosenberg's aggregation with multipliers M^{i−1}, M = 4: the whole constraint system collapses to one equality wx = W₀ with **coefficients ≤ 4^m — bit-length 2m = O(m)**, linear in the number of variables. This is where the "knapsack" format comes from: the budget constraint encodes the entire cut-polytope structure.

**Step 5 — positive data, inequality constraint (Corollary 3).** Shift costs v′(λ) = v(λ) + Mw with M = L/(W₀−C): optimal solutions stay on the hyperplane wx = W₀ even under the *inequality* constraint wx ≤ W₀, the curve translates by the constant MW₀, and M can be chosen so all costs are positive on λ ∈ (−2ⁿ, 2ⁿ). Result, her Corollary 3 verbatim: *a parametric cost knapsack problem with ½(9n²−7n) variables, an inequality constraint, positive weights, 2ⁿ−1 breakpoints in the optimal cost curve in the interval (−2ⁿ, 2ⁿ), and positive cost components.*

## The six-point checklist, answered

1. **Level structure**: there is none — no recursion. One-shot binary encoding (slopes 2^{j−1} on n source arcs realize all 2ⁿ slopes). The √ in 2^Ω(√m) comes purely from the quadratic variable blow-up in the cut → 0-1 → knapsack reductions (n graph nodes → Θ(n²) variables), not from a level hierarchy.
2. **Coefficient growth**: powers of 2 up to 2^{2n−3} in the cut problem; aggregation pushes weights to ≤ 4^m. Everything integral, bit-length O(m). **Better than the "hope scenario" — there is nothing to harden.**
3. **Multiplication mechanism**: none needed. The exponential envelope is built in the min-cut problem (the complete graph's pairwise costs −2^{i+j−3} produce the quadratic intercept −½m(2ⁿ−m−1)) and then *transported* into knapsack format by constraint aggregation. The budget constraint is still essential (without it the shifted costs make the problem trivial and the zonogon bound applies) — but its role is "carrier of aggregated structure," not the capacity-coupling recursion speculated in TECHNIQUE-MULMULEY-SHAH.md §5. That speculation is hereby corrected, not deleted (repo convention).
4. **Parametric data**: costs/profits only, affine in λ; weights and capacity fixed. Exactly the setting already verified to fit Mulmuley's framework (homogeneous; value curve = max/min of linear functions, hence piecewise-linear convex/concave).
5. **Breakpoint coordinates**: consecutive integers 2^{n−1}−m−1 < λ < 2^{n−1}−m, magnitude < 2^{n−1} — bit-length O(n) = O(√m). Both components of Mulmuley's β (data coefficients AND breakpoint coordinates, Def. 3.1) are poly. **β = O(m).**
6. **The 1987 ORSA/TIMS paper**: not needed for knapsack. (Her own Conclusions ask, as question (3), whether parametric shortest chain has polynomial breakpoints — the question her thesis and Mulmuley–Shah later answered with n^Ω(log n).)

## What this gives, assembled

**φ_knapsack(m, O(m)) ≥ 2ⁿ−1 with m = ½(9n²−7n), i.e., φ_knapsack(m, O(m)) = 2^Ω(√m)** — exponentially many breakpoints at poly bitsize, from a 1983 construction.

Plugging into Mulmuley's Theorem 3.3 (framework fit verified in DEEP-DIVE-CARSTENSEN-MULMULEY.md: homogeneous ✓, convex value curve ✓): **the decision version of 0/1 knapsack cannot be solved in the PRAM model without bit operations in o(m^{1/4}) time using 2^{o(m^{1/4})} processors, even with all numeric parameters restricted to O(m)-bit integers** — while ε-approximate knapsack ∈ SP (Ibarra–Kim, per Mulmuley's own easy-side list). The FPTAS-vs-exact split, unconditional, inside an algebraic model.

Charming closure: Carstensen's own final remark (p. 74) already proves the parametric version of this split — an ε-accurate heuristic (she cites Ibarra–Kim 1975) can approximate the curve pointwise but must be invoked ≥ 2ⁿ times to trace it, because ε-accuracy forces the approximation to change at every slope change. She saw the approximate/exact tension in 1983; Mulmuley's model makes it a theorem about parallel time.

> **Update 2026-07-19: all four caveats below are now closed** — the M-integrality bookkeeping is done as a lemma, the Thm 3.3 fine print (Def 3.1's four conditions, threshold decision format, Cor 3.4) is verified against Mulmuley's §3 full text, and the novelty sweep is complete (all nine papers co-citing Carstensen 1983 and Mulmuley 1999/1997 checked; none states the result; closest is Hrubeš–Yehudayoff CCC 2021, who explicitly avoid the bitsize parameter). See [DRAFT-KNAPSACK-PRAM-NOTE.md](DRAFT-KNAPSACK-PRAM-NOTE.md).

## Caveats before this is claimed anywhere

1. **M's integrality/magnitude** (Cor. 3): M = L/(W₀−C) need not be integral; take any integer M ≥ ⌈L/(W₀−C)⌉ (W₀−C ≥ 1 by integrality; L ≤ 2^O(n)·poly(m), so v′ stays ≤ 2^O(m)). One paragraph of bookkeeping in a write-up; she asserts "still 2ⁿ−1 breakpoints" — re-derive (curve translates by the constant MW₀ ⇒ breakpoints preserved exactly).
2. **Theorem 3.3 fine print**: re-verify against Mulmuley §3 that the decision version's formatting (max-form knapsack, "is opt ≥ K?") matches; his worked examples include max-form problems (maxflow), so no obstacle is expected.
3. **Novelty is not fully excluded.** The combination is stated nowhere in the texts checked (Mulmuley 1999 ✓, Mulmuley–Shah ✓, Shah's thesis ✓, Pellissier–Seiller ✓, Gajjar–Radhakrishnan ✓, 2025 parametric survey ✓ — none connects Carstensen's Cor. 3 to Thm 3.3). Before any public claim: one targeted sweep for anything citing *both* Carstensen 1983 and Mulmuley 1999.
4. The ½ in the cut-cost formula is an artifact of the undirected-line accounting; the input data themselves (2^{j−1}, −2^{i+j−3}, aggregated weights) are integers. No half-integrality issue in the instance.

## What the open problem becomes

- **Resolved (modulo write-up)**: φ_knapsack(n, poly(n)) = 2^Ω(n^{1/2}) — the "one lemma" of OPEN-PROBLEMS #1, answered affirmatively by Carstensen's own Corollary 3. δ = 1/2 achieved.
- **The successor problem is her own open question (2)** (Conclusions, p. 75): are there 0-1 families with m variables and 2^Ω(m) breakpoints (a^m, a > 1)? A yes at poly bitsize upgrades the PRAM bound from m^{1/4} to √m. Her construction's √ loss is the quadratic reduction overhead — avoiding the complete-graph encoding is the obvious first attack.
- The Mulmuley–Shah machinery (TECHNIQUE-MULMULEY-SHAH.md) is *not needed* for the base result. It stays relevant for: the 2^Ω(m) upgrade (where recursion/interval-splitting might beat one-shot binary encoding), the Subset Sum feasibility variant, and k-SUM.
- Write-up shape: a short note — Carstensen's Cor. 3 (restated with the bitsize accounting made explicit) + Mulmuley's Thm 3.3 + the two bookkeeping caveats = the theorem. Everything cited is verified against primary sources.
