# ART_n with the bitsize done — a maximum-rate parametric lower bound, and where the √-barrier actually comes from

> **Superseded as presentation of record by [MERGED-NOTE.md](MERGED-NOTE.md)** (2026-07-26). This file keeps the discovery-order detail and full verification trail for Theorem B.

*2026-07-21. The successor problem from DRAFT-KNAPSACK-PRAM-NOTE.md §7, executed. All computations verified by hand against HY's definition (shadows2021.pdf, Remark 3.8).*

## 1. The problem

ART_n = conv{(a, b) ∈ {0,1}ⁿ × {0,1}^{2n} : bin(b) = bin(a)²}, vertices v_k = (bits(k), bits(k²)) for k = 0,…,2ⁿ−1. Define the optimization problem **SqOpt** ("linear optimization over the graph of squaring"): given integer weights w ∈ Z^{3n}, compute F(w) = max_k ⟨w, v_k⟩ — i.e., find the integer k whose bits and whose square's bits maximize a given linear score. Decision version: threshold form "is F(w) ≥ t?" (∈ NP: guess k). Nonnumeric data: n. Numeric data: the 3n weights.

**Fit with Mulmuley Def. 3.1** — cleaner than knapsack on every count: nonnumeric part constant ✓ (just n); parameter count constant = 3n ✓; *no* constraints on the numeric data (unlike maxflow's nonnegativity — condition 3 is vacuous here) ✓; F well-defined for real weights ✓; homogeneous ✓ (fixed feasible set, linear objective: scaling w scales F); value graph = max of 2ⁿ linear functions = piecewise linear convex ✓ (maximization).

## 2. The explicit parametrization and the envelope lemma

Take w(λ) = w⁰ + λw¹ with

> w¹_{a,i} = 2^i, w¹_{b,i} = 0;  w⁰_{a,i} = 0, w⁰_{b,i} = −2^i  (so ⟨w(λ), v_k⟩ = kλ − k²),

on the interval [p, q] = [−1, 2^{n+1}−1].

**Lemma.** F(λ) = max_k (kλ − k²) has exactly 2ⁿ−1 breakpoints, at the odd integers λ = 2k+1, k = 0,…,2ⁿ−2.

*Proof.* kλ − k² ≥ jλ − j² ⟺ λ(k−j) ≥ (k−j)(k+j), i.e., λ ≥ k+j for j < k and λ ≤ k+j for j > k. The tightest are j = k∓1, so line k is optimal exactly on [2k−1, 2k+1]; consecutive lines meet at λ = 2k+1. (In particular each v_k is the unique optimum at λ = 2k, so all 2ⁿ points are vertices of ART_n, reproving σ(ART_n) = 2ⁿ.) ∎

**Bitsize ledger (Def. 3.1's β).** Coefficients: integers 2^i ≤ 2^{2n−1} — O(n) bits. Breakpoint vertices of G(P): (2k+1, F(2k+1)) = (2k+1, k²+k) — integers < 2^{2n+1} — O(n) bits. Interval endpoints — O(n) bits. **β(P) = O(n), ρ(P) = 2ⁿ−1.**

Since breakpoints ≤ #vertices − 1 = 2ⁿ−1 always (any parametrization), this is *exact*:

> **φ_SqOpt(Θ(n), O(n)) = 2ⁿ−1 = 2^{Θ(N)}** for input cardinality N = 3n — parametric complexity exponential *in the input cardinality* at *linear* bitsize, the maximum rate the quantity admits, achieved with equality by a five-line construction.

## 3. The theorem

By Mulmuley Thm. 3.3 (fine print already verified against his §3 for the knapsack note; SqOpt satisfies strictly fewer side conditions):

> **Theorem.** There is a constant b such that the decision version of SqOpt cannot be solved in the PRAM model without bit operations in √n/b time using 2^{√n/b} processors, even with all weights restricted to integers of bitlength ≤ an. In input-cardinality terms: no o(√N) time with 2^{o(√N)} processors.

Rate comparison: Mulmuley's own examples give 2^Ω(√N)-type parametric complexity in parameter count — maxflow φ = 2^Ω(nodes) with Θ(nodes²) arc parameters (Carstensen), mincost-flow likewise (Zadeh's network has O(n²) arcs), so their time bounds are N^{1/4}-type in parameter count. SqOpt's √N is the method's ceiling. (Caveat to check eventually: Murty's combinatorial-LP example — Mulmuley states φ(n, O(n)) = 2^Ω(n) with n = variables + constraints; whether Murty's matrix is sparse enough to make that exponential in the *parameter count* would require his 1980 construction. Until checked, claim SqOpt as "maximum-rate, with the simplest proof," not "first maximum-rate.")

## 4. Where the √-barrier actually comes from (the structural insight)

Carstensen's open question (2) asked for 0-1 problems with m variables and a^m breakpoints, a > 1. The answer now splits by what "0-1 problem" means:

- **As linear optimization over an explicit 0-1 family**: SqOpt answers it — feasible set ⊂ {0,1}^{3n}, breakpoints 2ⁿ−1 = (2^{1/3})^m with m = 3n. Done, affirmatively.
- **As an inequality-constrained 0-1 program**: expressing ART_n's feasible set by linear constraints requires linearizing the quadratic bit-identity bin(b) = (Σᵢ aᵢ2^i)² — McCormick variables u_ij = aᵢaⱼ, exactly Carstensen's Lemma-4 pattern — costing Θ(n²) variables. Then breakpoints = 2ⁿ = 2^{Θ(√m′)}: **the √ reappears, and it is precisely the cost of linearizing one quadratic.**

So the √-barrier in Carstensen's construction (and in HY's COR_n, dimension n² with σ = 2ⁿ) is not an accident of her cut gadget: parabola-type envelopes need a quadratic form, and writing a quadratic linearly over 0/1 variables costs a square. ART_n dodges it by computing the square *into the feasible set* (b's bits are the square) rather than into the constraint system. Consequences:

- **For knapsack itself the √ is intrinsic to this route**: aggregating the McCormick system back to a single constraint reproduces 2^{Θ(√m)}, no better than Carstensen. Whether φ_knapsack(m, poly(m)) = 2^{Ω(m)} is genuinely open in both directions — no trivial obstruction (slopes v¹x can take 2^m values), and no construction. This is the sharpened remaining open question on the knapsack side.
- The trade is *variables for structure*: SqOpt's feasible set is itself the graph of an arithmetic operation — "easy circuit, hard hull," the Thread-4 motif (subset-sum as coefficient extraction; the τ-conjecture's small-circuit integers) surfacing in the parametric world. The hull of the graph of squaring is, in bit-representation, a maximally complicated shadow object generated by a constant-size formula.

## 5. Remaining checks before claiming

1. ~~Same status as the knapsack note: the application of Thm 3.3 is statement-level (his §4–5 proof not line-audited)~~ **Done 2026-07-23** — [AUDIT-MULMULEY-THM33.md](AUDIT-MULMULEY-THM33.md): the proof uses only the Def-3.1 interface; bonus, the audit's ρ ≤ 4μ² fact shows SqOpt's Θ(n)-bit breakpoints meet the intrinsic Ω(log ρ) floor — optimal in a second sense. One expert pass still wanted for both notes together.
2. Murty 1980 sparsity check — sharpened by the 2025 survey (his LP: n_R variables, n_R/2 constraints, 2^{n_R/2} breakpoints, RHS-parametric + duality; matrix density unstated): resolution needs Murty 1980 itself (DOI 10.1007/BF01581642, Springer paywall). Affects only the "first at this rate" phrasing, not the theorem.
3. Novelty: HY's Remark 3.8 asserts σ(ART_n) = 2ⁿ but (their footnotes 2–3) they do no bitsize accounting and never touch Mulmuley's theorem with it; nothing in the nine-paper co-citation sweep does either. The parametrization, ledger, exactness observation, PRAM corollary, and the linearization analysis in §4 appear to be new. (One more targeted search worth doing before any public claim: papers citing HY 2021 — the paper is young; check nobody has since run the Mulmuley connection.)

## 6. Relation to the knapsack note

The two results are complementary halves of one story: **knapsack** (classical problem, √-rate bound m^{1/4}, the rate capped by the linearization barrier) and **SqOpt** (designed problem, maximum rate √N, showing the barrier is about constraint-representation, not about parametric complexity per se). A merged write-up would present Thm 3.3 once and both instantiations, with §4 as the connective tissue.
