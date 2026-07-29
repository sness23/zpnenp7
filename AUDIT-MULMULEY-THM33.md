# Audit of Mulmuley's proof of Theorem 3.3 (§§4–5 of the 1999 paper)

*2026-07-23. Purpose: upgrade the two results (DRAFT-KNAPSACK-PRAM-NOTE.md, ART-N-BITSIZE.md) from "statement-level application of Thm 3.3" to "proof-audited application." Method: structured read of §§4–5 of mulmuley1999.pdf — trace the quantifier chain, and locate exactly where each Definition 3.1 ingredient is used. Not a line-check of the §5 algebraic-geometry machinery (Milnor–Thom-type counting), which is standard.*

## Verdict

**The proof uses nothing about the optimization problem beyond the Definition 3.1 / homogeneity / integrality interface.** Both instantiations (knapsack via Carstensen Cor. 3; SqOpt via the parabola parametrization) satisfy every ingredient at the exact point where the proof consumes it. No hidden assumptions found — no membership in P, no graph structure, no constraint-system format, nothing problem-specific.

## The proof's architecture (and where each hypothesis is consumed)

**§4.1 — branching bound (problem-independent).** For the linear PRAM: restrict inputs to an affine family x = l(z), z ∈ Z^d. Memory contents are then linear forms in z (Lemma 4.4); each time step splits equivalence classes by a hyperplane arrangement, giving σ(t) ≤ [2p]^{dt} (Thm 4.3) and: an accepting machine induces a partition of R^d by ≤ [2p]^{dt}·pt hyperplanes with yes/no-labeled faces deciding the language on integer points (Thm 4.6). *Uses: only the model. d will be 3, always.*

**§4.2 — parameterization (homogeneity consumed, twice-over).**
- *Denominator clearing*: the parametrization's rational coefficients u, v (in uλ+v) are made integral by scaling all numeric parameters — legitimate **because the problem is homogeneous** (optimum scales by the same factor; value-graph shape preserved).
- *Integral two-parameter lift*: P̃(z₁, z₂) replaces uλ+v by uz₂+vz₁ (z₁, z₂ = denominator/numerator of λ), so every input in the family is genuinely integral. The input to the machine is (z₃, P̃(z₁,z₂)) with z₃ the decision threshold — d = 3.
- *Integrality of F and of the numeric parameters* is flagged by Mulmuley as essential (his Remark, §4.2) — both our problems have integral F on integral inputs ✓.

**§4.3 — the lattice problem (breakpoint bitsize consumed here).** Feasibility becomes: integer point (z₁,z₂,z₃) lies below fan(G) — **homogeneity used again**: z₃ ≤ P̃(z₁,z₂) ⟺ z₃/z₁ ≤ F(z₂/z₁), which is what makes the two-parameter lift a cone over the value graph G. Then:
- Def 3.1's inclusion of **breakpoint-vertex coordinates in β** is used exactly here: all vertices of G have numerators/denominators ≤ μ = 2^β, so G sits in the box |x|,|y| ≤ 2μ; the slab B at height μ̄ (log μ̄ = C·log μ) contains only integer points of bitsize ≤ 2 log μ̄ — this is what produces "integers of bitlength ≤ aβ(n)" in the theorem statement (permissibility constant a).
- **Theorem 4.9 (the core)**: any δ planes with ρ ≥ C·δ⁴ leave some cell of the slab containing integer points on both sides of fan(G) (pigeonhole over a cylinder decomposition with O(δ⁴) cells). With t = √(log ρ)/a′ and δ ≤ 2^{5t²}, choosing a′ makes δ⁴ ≪ ρ — **this is where the √(log φ) shape comes from**: p = 2^t processors ⇒ arrangement size 2^{O(t²)}, must stay below ρ.

**§5 — full model (multiplication).** Identical architecture: memory contents become polynomials of degree ≤ 2^t (Lemma 5.2), arrangements of ≤ 2^{20t²} algebraic surfaces of degree ≤ 2^t replace hyperplanes (Thm 5.8), the same fan(G)/slab lattice argument closes it (§5.3 restates (1)–(2) verbatim). Theorem 3.3 = Theorem 5.7 applied to a maximizing parametrization. *No additional problem assumptions enter.* §6 extends to randomized; not needed by our notes.

## Extra facts the audit surfaced

1. **ρ ≤ 4μ², i.e., β ≥ (log ρ)/2 − 1 intrinsically**: a parametrization can never have more than ~4^β breakpoints, because ρ segments force ρ−1 distinct vertex x-coordinates, all rationals of bitsize ≤ β. Consequences: (a) **SqOpt's ledger is optimal in a second sense** — its Θ(n)-bit breakpoints meet the Ω(log ρ) floor for ρ = 2ⁿ−1; (b) for the sharpened knapsack question, 2^Ω(m) breakpoints would *require* Ω(m)-bit breakpoint coordinates — poly bitsize suffices, so no obstruction from this side; (c) the absolute ceiling is φ(n, β) ≤ 4^{β+1}.
2. Theorem 4.1 is stronger than Thm 3.3's headline: the trade-off form log φ/(b·log p) time with p processors — **but only for the *linear* PRAM** (grep-confirmed: Thm 5.7, the full model, states only the √ form). A merged write-up may quote the trade-off for the linear PRAM and must use the √ form for the full model.
3. The nonuniformity remark after Thm 5.6: the machine only needs to be correct *on the parametrized family* — the lower bound is nonuniform w.r.t. the parametrization, stronger than stated.
4. The "arithmetic linear PRAM" aside (§4.3 Remark): if running time may not depend on bitlengths at all, the bound needs no bitsize control (δ ≥ ρ outright) — this is the regime Hrubeš–Yehudayoff implicitly work in, which is exactly why they could avoid the bitsize parameter and why our accounting is the missing piece, not a triviality they skipped.

## Murty check (the §3 caveat of ART-N-BITSIZE.md), sharpened

The 2025 survey (§ on parametric LP, citing Murty [120]): his construction is a single-parametric LP with n_R variables, m_R = n_R/2 constraints, and 2^{n_R/2} optimal solutions, RHS-parametric, transferred to cost-parametric by LP duality. Whether its *numeric-parameter count* is Θ(n_R) or Θ(n_R²) depends on the density of his constraint matrix, which the survey does not state. **Resolution requires Murty 1980** (Math. Programming 19:213–219, DOI 10.1007/BF01581642 — Springer paywall; pocketz candidate). Until then, SqOpt's phrasing stays "maximum-rate with the simplest proof," not "first at maximum rate."

## Status upgrade

Both notes are now **proof-audited applications**: the remaining trust surface is (i) the standard algebraic-geometry counting in §5 (Milnor–Thom style, not re-derived here) and (ii) arithmetic slips in my own two constructions — both appropriate targets for one human expert pass, which remains the last gate before any public claim.
