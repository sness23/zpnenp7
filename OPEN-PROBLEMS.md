# Open problems

Six candidate research questions distilled from the investigation, ordered roughly by concreteness (most actionable first).

## 1. The Mulmuley–Shah hardening for knapsack ⭐ (most concrete)

**Question**: Is φ_knapsack(n, poly(n)) = 2^Ω(n^δ)? — i.e., is there a parametric 0/1-knapsack construction with profits affine in λ, *integral* data of *polynomial bitsize* (including the breakpoint coordinates), and exponentially many breakpoints?

**Status**: Carstensen (1983) proved the bitsize-oblivious version (exponential breakpoints; journal headline 2^Ω(√n)); her constant-magnitude upper bound (linear breakpoints for costs in [−M,M], M constant) shows growing coefficients are necessary. The precedent exists: Mulmuley–Shah (CCC 2000 / JCSS 2001) did exactly this hardening for her shortest-path construction (φ(n,∞) → φ(n, O(log³n))). Nobody has done knapsack — confirmed against Shah's full thesis (no knapsack content). **The technique is now extracted in [TECHNIQUE-MULMULEY-SHAH.md](TECHNIQUE-MULMULEY-SHAH.md)**, including the transferable template, the bitsize formula (levels² × log per-level multiplier — note the poly-bitsize target gives far more slack than MS's polylog), the capacity-coupling multiplication problem, and a reading checklist for Carstensen's paper.

**Payoff**: via Mulmuley's Theorem 3.3 (framework fit verified — homogeneous, convex), an **unconditional** lower bound: exact decision knapsack has no polylog-time poly-processor algorithm in the PRAM model without bit operations at poly bitlengths, while ε-approximate knapsack ∈ SP (Ibarra–Kim). Geometric formulation to guide the construction: poly-bitsize integral (w, K, a, b) whose knapsack-hull 2D shadow has 2^Ω(n^δ) vertices; the budget constraint is essential (unconstrained shadow = zonogon, ≤ 2n vertices).

**Blocking item**: ~~Carstensen's journal paper — Math. Programming 26:64–75 (1983), DOI 10.1007/BF02591893 (ILL).~~ **Obtained and verified 2026-07-13 — and the answer is YES, by her own Corollary 3**: the construction is natively poly-bitsize (integral data ≤ 4^m, integer breakpoints of magnitude < 2^n), giving φ_knapsack(m, O(m)) = 2^Ω(√m) with no hardening needed. See [CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md) for the verification. **2026-07-19: all write-up caveats closed and the note drafted** — [DRAFT-KNAPSACK-PRAM-NOTE.md](DRAFT-KNAPSACK-PRAM-NOTE.md) (M-integrality lemma, Def 3.1 fit verified against Mulmuley §3, novelty sweep of all nine co-citing papers complete; closest prior art Hrubeš–Yehudayoff CCC 2021 explicitly avoids the bitsize parameter). **Successor problem, sharpened**: her open question (2) — 2^Ω(m) breakpoints — is structurally answered by Hrubeš–Yehudayoff's ART_n polytope (shadow 2ⁿ in dimension 3n, same parabola-by-binary-encoding pattern); what remains is the ART_n bitsize accounting + homogeneous-problem formulation, which would lift the PRAM bound from m^{1/4} to √m (draft §7). **2026-07-21: done — [ART-N-BITSIZE.md](ART-N-BITSIZE.md)**: φ_SqOpt(Θ(n), O(n)) = 2ⁿ−1 exactly, unconditional √n bound, and the split answer to her question (2): yes for explicit 0-1 families (SqOpt), while for inequality-constrained 0-1 programs the √ is the cost of linearizing one quadratic — so **whether φ_knapsack(m, poly(m)) = 2^Ω(m) is the remaining open question**, now with a structural reason to suspect the answer differs from the family setting.

**Follow-ons**: same question for decision Subset Sum (feasibility — needs a threshold reformulation to fit the homogeneous framework) and k-SUM; whether the Pellissier–Seiller semantic framework absorbs fine-grained statements (algebraic-model analogue of the SETH-based Subset Sum bound).

## 2. Fine-grained GCT

Can occurrence/multiplicity obstructions prove any *concrete polynomial* lower bound (even n²) for an explicit problem? Candidate target: k-SUM's algebraic avatar — the degree-k elementary-symmetric slice of ∏(1+xᵢz). Unlike general subset-sum polynomials, e_k *is* symmetry-rich, so the symmetry-characterization obstacle may be avoidable. Nothing published connects 3SUM/k-SUM conjectures to GCT (verified July 2026). Honest counterweight: fine-grained conjectures live in bit-model RAM; GCT in algebraic models — bridging needs either algebraic analogues of the conjectures or transfer theorems à la Mulmuley (problem #1 is the prototype).

## 3. The saturation boundary

GCT VI's saturated-IP paradigm is open for Kronecker subfamilies. Which families beyond bounded-rows admit saturation-like theorems putting positivity in P? Where exactly is the boundary between Pak–Panova's O(log N) bounded-row regime and IMW's NP-hardness — number of rows? partition shape? This is the "which phase does the coefficient live in" question, and it's where the flip's remaining hope is concentrated (stretched/asymptotic positivity ∈ NP∩coNP via moment polytopes).

## 4. BVP ↔ GCT: linking the conditional worlds

The Binary Value Principle connects IPS lower bounds to the Shub–Smale τ-conjecture; Mulmuley's GCT-RH paper connects GCT's positivity hypotheses to the finite-field Riemann Hypothesis. Both routes run through "integers/polynomials with small circuits." Is there any formal implication between the two conditional worlds? A theorem "GCT positivity hypotheses ⟹ BVP is hard for IPS" (or the converse) would unify the two roads to VP≠VNP.

## 5. A quantum flip?

Kronecker positivity is NP-hard and in QMA; **QMA-completeness is open**. (a) Is it QMA-complete? (b) If positivity ∈ BQP for the specific families GCT needs, does a "quantum flip" — quantum-verifiable obstructions — become a coherent program? Nobody has formulated what that would even mean.

## 6. Which phase do plethysms fall in?

Schubert coefficients dropped below NP-hardness via arithmetic-geometry tools (AM∩coAM under GRH; BPP positivity, 2025). Do the plethysm subfamilies GCT actually needs (multiplicities in coordinate rings of det/perm orbit closures) admit similar AM∩coAM / BPP results, or are they stuck in the NP-hard phase with general plethysms? Each past "easy phase" discovery (Knutson–Tao for LR; Pak–Robichaux for Schubert) reshaped its subfield.
