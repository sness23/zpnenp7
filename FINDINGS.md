# Findings — the six threads

Consolidated results of the investigation. Everything cited is listed with links in [BIBLIOGRAPHY.md](BIBLIOGRAPHY.md).

## Thread 0 (background) — Langlands and P vs NP

- No theorem "Langlands conjecture ⟹ complexity separation" exists. Shared tools, no shared theorems.
- GCT is the deliberate import: permanent vs determinant via orbit closures and representation theory; the positivity hypotheses are modeled on Kazhdan–Lusztig positivity / Weil conjectures (Mulmuley's GCT-RH paper). The no-go theorem (Bürgisser–Ikenmeyer–Panova 2016) killed occurrence obstructions for superpolynomial bounds; multiplicity obstructions survive and have a first toy win (Dörfler–Ikenmeyer–Panova 2019/2020).
- Reversed bridge: Edixhoven–Couveignes compute modular-form coefficients (Ramanujan τ(p)) in time poly(log p) — algorithms *inside* the Langlands world.
- Structural reason GCT can't just be aimed at Subset Sum: the method needs polynomials characterized by their symmetry groups (perm/det are); subset-sum generating polynomials aren't.

## Thread 1 — Subset Sum's family makes GCT's own coefficients hard

The hardness zoo of GCT's obstruction candidates, with verified reduction sources (✓ = checked in the paper's full text):

| Coefficient | Counting | Positivity / vanishing | Hardness source |
|---|---|---|---|
| Kostka K_{λμ} | #P-complete | in P (Gale–Ryser) | 2×k contingency tables via Knuth/RSK (Narayanan) |
| Littlewood–Richardson | #P-complete; **#P-hard in binary via Knapsack** | in P (Knutson–Tao saturation + LP) | Narayanan |
| Kronecker g(λ,μ,ν) | #P-hard; in #BQP | **NP-hard** | **3D Matching** ✓ (Ikenmeyer–Mulmuley–Walter) |
| Reduced Kronecker | #P-hard | **NP-hard** | Pak–Panova; "all Kroneckers are reduced Kroneckers" (2023) makes the identification exact |
| Plethysm | #P-hard | **NP-hard** | **2D X-Ray tomography** chain ✓ (Fischer–Ikenmeyer; GGP 1999) |
| S_n character χ^λ(μ) | \|χ\|, χ² ∉ #P unless PH collapses | vanishing **C₌P-complete**, positivity **PP-complete** | #CircuitSAT → #3DM → #4DM → #SetPartition ✓ (Ikenmeyer–Pak–Panova) |
| Schubert c^w_{u,v} | — | **AM ∩ coAM under GRH**; positivity in **BPP** (2025) | Pak–Robichaux — first family *below* NP-hardness |

Irony at the heart of GCT: the flip needs obstructions to be efficiently *findable*; detecting them is NP-hard to PP-complete.

## Thread 2 — The knapsack phase diagram (the central insight)

GCT's structure constants **are** knapsack-type lattice-point counts (Kostka/LR count lattice points in Gelfand–Tsetlin/hive polytopes; Kronecker/plethysm are *signed* counts — knapsack counting with cancellation). Their complexity reproduces knapsack's phase diagram:

| Knapsack world | GCT coefficient world |
|---|---|
| Counting solutions #P-complete | Kostka/LR #P-complete (binary via Knapsack itself) |
| Feasibility easy when LP relaxation exact | LR positivity ∈ P (Knutson–Tao **saturation**) |
| Fixed dimension ∈ P (Lenstra/Barvinok) | Bounded rows ∈ P (Christandl–Doran–Walter via Barvinok); positivity O(log N) (Pak–Panova) |
| General feasibility NP-complete | Kronecker/plethysm positivity NP-hard |
| Asymptotic/LP limit tractable | Stretched positivity = moment-polytope membership ∈ NP ∩ coNP (BCMW) |

Hardness lives exactly in the gap between a coefficient and its polytope: Kronecker coefficients fail saturation ("holes": g(λ,μ,ν)=0 but g(nλ,nμ,nν)>0); LR coefficients don't.

**GCT VI makes this the program's official target**: Mulmuley formulates the flip via *saturated and positive integer programming* — the success criterion is that (a small relaxation of) the structure constants' positivity lands in knapsack's easy phase. The post-2015 hardness results show the unrelaxed versions don't; the moment-polytope NP∩coNP result is the door left open.

## Thread 3 — Subset-sum axioms in algebraic proof complexity

The strongest live link to VP≠VNP (GCT's actual target). In the Ideal Proof System (IPS, Grochow–Pitassi — refutation size measured by circuit size; superpolynomial IPS lower bounds imply VP-vs-VNP-type separations), the canonical hard instances are **subset-sum axioms**. Timeline:

- CCC 2016: Forbes–Shpilka–Tzameret–Wigderson — first lower bounds for subset-sum variants in restricted IPS fragments.
- STOC 2020: Alekseev–Grigoriev–Hirsch–Tzameret — the **Binary Value Principle** Σ2^{i−1}xᵢ = −1 (literally an infeasible subset-sum instance); conditional superpolynomial IPS lower bounds from the Shub–Smale τ-conjecture.
- FOCS 2022: Govindasamy–Hakoniemi–Tzameret — constant-depth multilinear IPS.
- STOC 2024: Hakoniemi–Limaye–Tzameret — functional lower bounds; Dec 2024 extension (symmetry/lifting/barriers).
- ICALP 2025: positive characteristic; FSTTCS 2025: Chatterjee et al. — formulas and sums of ROABPs.

Every major algebraic proof-complexity lower bound of the past decade has a subset-sum instance at its center.

## Thread 4 — Subset Sum's algebraic avatar (conceptual)

- Subset Sum = **coefficient extraction**: ∏ᵢ(1+z^{aᵢ}) is a tiny circuit; counting solutions = one coefficient of an exponentially-high-degree monomial. "Easy circuit, hard coefficient" is the VP/VNP phenomenon in miniature.
- The pseudo-polynomial DP table is a small **algebraic branching program** (width = target t); ABPs are the determinant's complete class. Unary Subset Sum lives inside small determinants; binary encoding is the hardness.
- The τ-conjecture (integers like n! lack small circuits) connects this to the Binary Value Principle and to P_ℂ ≠ NP_ℂ.

## Thread 5 — Parametric complexity: the proto-GCT model (deepest thread)

See [DEEP-DIVE-CARSTENSEN-MULMULEY.md](DEEP-DIVE-CARSTENSEN-MULMULEY.md) for the full verification work. Summary:

- GCT grew out of Mulmuley's 1999 **P ≠ NC without bit operations**. Its Theorem 3.3 converts exponential *parametric complexity* φ(n, β(n)) (breakpoints of the optimal-value curve under poly-bitsize affine parametrization) into unconditional parallel lower bounds, even at restricted input bitlengths.
- Carstensen (1983, Murty's student) proved parametric knapsack has exponentially many breakpoints (journal headline: 2^Ω(√n)); for constant-magnitude integer costs the count is linear, so her construction needs growing coefficients. **Update 2026-07-13 (paper obtained, verified)**: the growth is tame — powers of 2, aggregated weights ≤ 4^m — so the construction is **natively poly-bitsize** and the anticipated hardening is unnecessary; see [CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md).
- Knapsack verifiably fits Theorem 3.3's framework (homogeneous; convex value function). Mulmuley himself never claimed a knapsack lower bound — he put *ε-approximate* knapsack on the easy side (∈ SP, via Ibarra–Kim).
- Precedent: Carstensen's *shortest-path* construction was **bitsize-oblivious** (φ(n, ∞)); Mulmuley–Shah (CCC 2000 / JCSS 2001) hardened it to φ(n, O(log³n)) — full technique extracted in [TECHNIQUE-MULMULEY-SHAH.md](TECHNIQUE-MULMULEY-SHAH.md). **But her knapsack construction turned out not to need hardening** (2026-07-13, primary source verified): it is poly-bitsize as published, so the unconditional consequence is assembled directly — *exact decision knapsack has no o(m^{1/4})-time 2^{o(m^{1/4})}-processor algorithm in the model at poly bitlengths, while its ε-approximation provably is in SP* — knapsack's FPTAS-vs-exact split reproduced unconditionally inside an algebraic model. Write-up caveats in [CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md).
- Geometric dictionary: breakpoints = vertices of the 2D shadow of the knapsack 0/1 integer hull; unconstrained shadow is a zonogon (≤2n vertices), so the budget constraint is essential; exponential Pareto sets (pᵢ=wᵢ=2ⁱ) are cheap but their shadows are trivial.

## Thread 6 — Quantum, Schubert, and the fine-grained gap

- **Quantum**: Kronecker coefficients ∈ #BQP (ranks of efficiently measurable projectors); positivity ∈ QMA (Bravyi–Chowdhury–Gosset–Havlíček–Zhu 2024, + follow-ups extending to plethysms). QMA-completeness open. Quantum verification is a "third door" past classical hardness, alongside polytopes and (for Schubert) arithmetic geometry.
- **Schubert frontier (2024–25)**: vanishing in AM∩coAM under GRH; positivity in probabilistic polynomial time (Pak–Robichaux); extended to Gromov–Witten invariants. First structure-constant family to land below NP-hardness — the zoo has phases.
- **Fine-grained × GCT: unexplored** (as of July 2026). Existing "algebraic 3SUM" is computational geometry only. A fine-grained GCT (polynomial-degree obstructions, e.g. for k-SUM's elementary-symmetric avatar — which *is* symmetry-rich) is open territory; the parametric thread is the closest existing precedent in spirit. The three communities involved (proof complexity, GCT/algebraic combinatorics, fine-grained) are socially disjoint — the gap may be partly sociological.
