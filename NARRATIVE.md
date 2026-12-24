# Narrative — how the conversation unfolded

Chronological record of the research conversation, 2026-07-08 → 2026-07-10.

## Round 1 — "You know the Langlands program, right? Has anyone linked it to P ≠ NP?"

Answer after verification searches: **no direct theorem exists** — the honest summary is *shared tools, no shared theorems*. But one serious program deliberately imports the Langlands toolkit into complexity theory:

- **Geometric Complexity Theory** (Mulmuley–Sohoni) attacks P vs NP via permanent-vs-determinant (VP vs VNP) using geometric invariant theory and representation theory of GL_n. Mulmuley explicitly argued (arXiv:0908.1936) that GCT's positivity hypotheses resemble Kazhdan–Lusztig positivity, proved via Deligne's Riemann Hypothesis over finite fields — the perverse-sheaf/étale-cohomology machinery that powers geometric Langlands. His timeline estimate: ~100 years.
- Caveat: Bürgisser–Ikenmeyer–Panova (2016) proved *occurrence obstructions* cannot separate permanent from determinant; the program survives via multiplicity obstructions.
- Weaker bridges: Edixhoven–Couveignes (computing modular-form coefficients in poly time — complexity applied *to* Langlands objects), and the hidden subgroup problem (Langlands-flavored harmonic analysis, no actual Langlands machinery).
- Why the gap: P≠NP's barriers (relativization, natural proofs, algebrization) are what pushed Mulmuley to non-constructive algebraic geometry; no complexity statement equivalent to a Langlands conjecture is known.

## Round 2 — "Let's look for connections between GCT and Subset Sum"

Initial hunch: Subset Sum appears inside GCT's hardness proofs. Verification against paper full texts gave a **mixed picture — two corrections and three real threads**:

**Corrections (hunches that were wrong):**
1. Ikenmeyer–Mulmuley–Walter's NP-hardness of Kronecker positivity reduces from **3D Matching**, not Subset Sum (verified in paper text).
2. Fischer–Ikenmeyer's NP-hardness of plethysm positivity reduces from **2D X-Ray tomography**, not Subset Sum (verified in paper text).

**Real threads:**
1. **Narayanan's Knapsack reduction**: computing Littlewood–Richardson coefficients is #P-hard *under binary encoding via Knapsack* — the most literal link. (Unary case: via counting 2×k contingency tables through Knuth's RSK correspondence.)
2. **Subset-sum axioms in proof complexity**: the Ideal Proof System (Grochow–Pitassi) connects proof-size lower bounds to VP≠VNP, and the canonical hard instances are subset-sum axioms (Σaᵢxᵢ − t has no Boolean root) — FSTW 2016 onward.
3. **Conceptual**: Subset Sum = coefficient extraction from the tiny circuit ∏(1+z^{aᵢ}); pseudo-polynomial DP = small algebraic branching program; VP/VNP's "easy circuit, hard coefficient" phenomenon.

## Round 3 — "Keep going"

Deepened all threads; the **knapsack phase diagram** crystallized as the central insight:

- GCT's structure constants are (signed) lattice-point counts — multidimensional knapsack counting with cancellation.
- The complexity landscape matches knapsack regime-for-regime: saturation ↔ LP-exactness (LR positivity in P via Knutson–Tao); bounded rows ↔ fixed dimension (Barvinok/Lenstra, Christandl–Doran–Walter); holes/saturation-failure ↔ NP-hardness (IMW); stretched coefficients ↔ moment-polytope membership in NP∩coNP (BCMW).
- **GCT VI** turned out to formulate the program's endgame *as* saturated/positive integer programming — GCT's success criterion is literally "prove these knapsack-type problems live in the easy phase."
- Also verified: characters PP-complete (Ikenmeyer–Pak–Panova, via a #CircuitSAT→#3DM→#4DM→#SetPartition chain — third correction: not numerical Partition); reduced Kroneckers as hard as full ones; quantum results (Kronecker in #BQP, positivity in QMA — Bravyi et al. 2024); fine-grained × GCT confirmed unexplored.

## Round 4 — "Keep going and document everything"

Wrote the single-page survey `~/data/vaults/docs/ANALYSIS-gct-subset-sum-langlands.md` with all threads, tables, corrections, and sources.

## Round 5 — "Keep going"

New threads closed:
- **Parametric complexity discovered as Thread 5** — the deepest answer: GCT grew out of Mulmuley's 1999 P≠NC-without-bit-operations theorem, whose engine converts *parametric complexity* (breakpoints of the optimal-value curve) into unconditional parallel lower bounds; Carstensen's 1983 thesis proved parametric knapsack has exponentially many breakpoints.
- Multiplicity obstructions status: first toy win (Dörfler–Ikenmeyer–Panova 2019/2020).
- QMA-completeness of Kronecker positivity: still open.
- Excluded a fringe spin-glass "knapsack lower bound" paper (arXiv:2506.12080) with an explanatory note.

## Round 6 — "Keep going, write more docs, make a vault at ~/data/vaults/zpnenp"

Created the **13-note research vault** (INDEX, background pair, five core-thread notes, three frontier notes, open-problems, reading-list, people-map), with verified reading list (Aaronson's survey, Landsberg's book, Panova's surveys, Wigderson, Bürgisser 2024) and the observation that the three research communities involved are socially disjoint.

## Round 7 — "Keep going" (the primary-source deep dive)

Obtained **Mulmuley 1999 full text** (free mirror) and grepped it:
- **Plot twist**: knapsack appears once — on the *easy* side. ε-approximate knapsack ∈ SP (strongly polynomial, no bit ops) via Ibarra–Kim. No knapsack lower bound is claimed anywhere in the paper; an earlier search-synthesis claim to the contrary was **corrected** in the vault.
- Extracted **Theorem 3.3 verbatim** (the parametric→parallel transfer theorem) and Definition 3.1 (bitsize counts both coefficients *and breakpoint coordinates*).
- Verified **knapsack fits the framework**: homogeneous ✓ (scaling profits+weights+capacity scales the optimum), convex piecewise-linear value function ✓ (max of finitely many linear functions).
- Open problem #6 reduced to one lemma: *is φ_knapsack(n, poly(n)) exponential?*

## Round 8 — "Give me info on Carstensen's thesis, I'll try to find it"

- Full citation assembled: Patricia J. Carstensen, *The Complexity of Some Problems in Parametric Linear and Combinatorial Programming*, PhD, University of Michigan, 1983; advisor **Katta G. Murty** (whose own 1980 parametric-LP construction is Theorem 3.5(1) in Mulmuley's paper — student extended advisor).
- Found it digitized on UM's Deep Blue (handle 2027.42/159350).

## Round 9 — "I can't find the PDF"

- Mystery solved: the Deep Blue PDF is **UM-restricted**; its filename `8314249.pdf` leaks the **ProQuest order number**.
- Better: discovered via the 2025 linear-parametric-optimization survey (arXiv:2501.11544, §4.5.1) that **the knapsack result is in her journal paper** (Math. Programming 26:64–75, 1983) — easier to obtain than the thesis.
- Extracted her precise statements from the survey: breakpoints **exponential in the number of items** (journal abstract: 2^Ω(√n)) even with positive costs on a compact interval; but **linear in n** for integer coefficients bounded by a constant M — so the exponential construction needs coefficients of growing magnitude (consistent with poly bitsize, but unconfirmed).

## Round 10 — "Keep going" (the precedent round)

Hunted for the construction's bitsize in free secondary sources:
- 2025 survey: no construction details.
- Disser et al. 2024 (exponential shadow-path constructions for simplex pivot rules): does **not** cite Carstensen; admits its own coefficients "may blow up in size" — bitsize-hardening exponential shadows is a live technical theme.
- Röglin's smoothed-analysis notes: the classic pᵢ=wᵢ=2ⁱ instance gives exponential *Pareto sets* at poly bitsize — but those points are collinear, so **exponential Pareto sets are cheap; exponential shadows (= breakpoints) are not**.
- **The decisive find** (Gajjar–Radhakrishnan full text): Carstensen's shortest-path result was **φ(n, ∞)** — bitsize-oblivious — and the hardening to φ(n, O(log³n)) was Mulmuley–Shah's separate contribution (CCC 2000 / JCSS 2001 — "CCC 2001" in earlier drafts was a citation slip), later extended to planar graphs with an explicit PRAM corollary.
- **Conclusion**: her knapsack construction is likely bitsize-oblivious as published, and nobody has hardened it. Open problem #6 (renumbered to **#1** in the final OPEN-PROBLEMS.md ordering) is exactly: **do a Mulmuley–Shah for knapsack**. Geometric formulation: construct poly-bitsize integral data whose knapsack-hull 2D shadow has exponentially many vertices (the budget constraint is essential — the unconstrained shadow is a zonogon with ≤ 2n vertices).

## Round 11 — /zlog + this write-out

Session logged to `~/data/vaults/log/LOG-2026-07-10.md`; this repo written as the complete standalone record.

## Round 12 (2026-07-13) — "whats next" → the Mulmuley–Shah technique extraction

While waiting on the Carstensen ILL, executed the highest-value unblocked step: obtained the **full Mulmuley–Shah text** (the author copy at Shah's UChicago page is the complete 15-page JCSS version — its broken PDF metadata claims 6 pages, which had hidden the construction sections), plus Shah's 114-page thesis (grepped: **no knapsack content** — confirming the hardening was never attempted) and the blocking-flows TR. Wrote [TECHNIQUE-MULMULEY-SHAH.md](TECHNIQUE-MULMULEY-SHAH.md): the interval-oblivious gadget, the λ/N-rescaling, the K-ladder, the bitsize formula (≈ levels² × log per-level multiplier), the transferable template, and a six-point reading checklist for Carstensen. Fixed the "CCC 2001" citation slip (actual: CCC 2000 / JCSS 2001).

## Round 13 (2026-07-13) — "i got it!" — Carstensen falls, and the problem inverts

The user obtained the Carstensen PDF. Read in full, key pages verified visually (OCR mangles exponents). **The plot twist inverting Round 10's conclusion**: her *knapsack* construction (unlike her shortest-path one) is **natively poly-bitsize** — a one-shot binary encoding (source-arc slopes 2^{j−1}, line costs −2^{i+j−3}) builds a 2ⁿ-slope envelope in a min-cut problem with breakpoints at consecutive integers; Rosenberg aggregation (weights ≤ 4^m) transports it into inequality-form knapsack with positive data (her Corollary 3). So φ_knapsack(m, O(m)) = 2^Ω(√m) **was proved in 1983**, and open problem #1's "one lemma" needs no new construction — the unconditional PRAM-without-bit-ops bound (no o(m^{1/4}) time with 2^{o(m^{1/4})} processors for exact decision knapsack, vs ε-approximate ∈ SP) is assembled modulo write-up caveats. The §5 capacity-coupling speculation in the technique note was wrong (corrected, preserved); the MS machinery is now aimed at the successor problem — Carstensen's own 1983 open question (2): 2^Ω(m) breakpoints. Full verification: [CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md).

## Round 14 (2026-07-16 → 19) — "keep going": the sweep, the fine print, and the draft

Closed all remaining caveats:

- **Novelty sweep, done rigorously**: Semantic Scholar citation intersection — exactly nine works cite both Carstensen 1983 and Mulmuley (1999 or the 1997 EA). All checked; none states the knapsack bound. Decisive find: **Hrubeš–Yehudayoff, *Shadows of Newton Polytopes* (CCC 2021)** — their Thm 1.4 formalizes our breakpoints=shadow-vertices dictionary and they discuss Mulmuley's model, but footnotes 2–3 explicitly *avoid* the bitsize parameter, and knapsack never appears. The bitsize accounting is exactly the unclaimed contribution. Also striking: Mulmuley 1999 cites Carstensen's journal paper (for maxflow) while listing knapsack on the easy side — the two halves of the theorem shared a bibliography for 27 years.
- **Thm 3.3 fine print verified** against Mulmuley's §3 full text: Def 3.1's four conditions (constraints maintained along the parametrization — this is what Cor. 3's positivity buys), the rational-bitsize definition covering breakpoint coordinates, the threshold decision format, Cor 3.4's additive-approximation extension.
- **M-integrality bookkeeping** done as a lemma (integer M ≥ both ⌈L/(W₀−C)⌉ and max|v_i(λ)|, plus w_i ≥ 1, gives slice-optimality, positivity, and breakpoint preservation).
- Wrote **[DRAFT-KNAPSACK-PRAM-NOTE.md](DRAFT-KNAPSACK-PRAM-NOTE.md)** — paper-style statement of the theorem with all of the above.
- **Bonus find**: HY's ART_n polytope (binary encodings of (m, m²), shadow 2ⁿ in dimension 3n) structurally answers Carstensen's 1983 open question (2), beating the √-barrier — its bitsize accounting + homogeneous-problem formulation is the new successor problem (would lift m^{1/4} to √m).
- All downloaded paper PDFs copied into the repo (gitignored — mixed copyright) and archived in the vault's `papers/`.

## Round 15 (2026-07-21/22) — "yes, ART_n": the second theorem, and the √-barrier explained

Executed the successor problem ([ART-N-BITSIZE.md](ART-N-BITSIZE.md)). The accounting is *cleaner* than knapsack's — fixed feasible set, no constraints to maintain, Def 3.1's condition 3 vacuous. Explicit parametrization ⟨w(λ), v_k⟩ = kλ − k² (a-bits carry slope 2^i·λ, b-bits carry intercept −2^i); line k optimal exactly on [2k−1, 2k+1]; **2ⁿ−1 breakpoints at odd integers, everything O(n) bits — and this meets the trivial upper bound (breakpoints ≤ vertices−1), so φ_SqOpt(Θ(n), O(n)) = 2ⁿ−1 exactly**. Theorem: unconditional √n bound for the SqOpt decision problem in the model — the method's ceiling rate (Mulmuley's own examples are N^{1/4}-type in parameter count). Structural payoff: Carstensen's open question (2) splits — YES for explicit 0-1 families (SqOpt), but expressing ART_n as an inequality-constrained 0-1 program costs Θ(n²) McCormick variables (her own Lemma-4 pattern), resurrecting the √: **the √-barrier is exactly the price of linearizing one quadratic**. So the remaining knapsack-side question is whether φ_knapsack(m, poly(m)) = 2^Ω(m), with a structural reason to suspect not. HY-citation follow-up search: nobody has run the Mulmuley connection since 2021.

## Round 16 (2026-07-23) — "keep going": the proof audit

Removed the last soft spot: a structured audit of Mulmuley's actual proof (§§4–5), tracing the quantifier chain and locating where each hypothesis is consumed ([AUDIT-MULMULEY-THM33.md](AUDIT-MULMULEY-THM33.md)). Verdict: the proof touches nothing about the problem beyond the Def-3.1/homogeneity/integrality interface — homogeneity is spent twice (denominator clearing; the fan/cone identity z₃/z₁ ≤ F(z₂/z₁)), breakpoint-coordinate bitsize exactly at the bounding-box/slab step, and the √(log φ) shape falls out of δ ≤ 2^{5t²} vs ρ ≥ Cδ⁴. Extras: the intrinsic bound ρ ≤ 4μ² (so SqOpt's breakpoint bitsize is optimal, and 2^Ω(m) knapsack breakpoints would need Ω(m)-bit coordinates — no obstruction); the stronger trade-off form log φ/(b log p); the observation that HY work in the "arithmetic" regime where bitsize is ignorable, explaining exactly why the accounting was the missing piece. Murty caveat sharpened via the 2025 survey (n_R vars, n_R/2 constraints, density unstated) — resolution needs Murty 1980 (Springer paywall; pocketz candidate). Both results now proof-audited; the single remaining gate is one human expert pass.

## Round 17 (2026-07-26) — "please continue": the merged note

Wrote [MERGED-NOTE.md](MERGED-NOTE.md), the consolidated presentation of record: the model and transfer theorem stated once (with the audit-verified interface and the intrinsic ρ ≤ 4·2^{2β} breakpoint-bitsize floor), Theorem A (knapsack, m^{1/4}, the FPTAS-vs-exact split) and Theorem B (SqOpt, √n, exact maximum-rate parametric complexity) as parallel instantiations, the §4 linearization analysis as connective tissue (constraint route vs feasible-set route for realizing the parabola's quadratic), and the discussion/open-problems apparatus. Also grep-confirmed a precision point: Mulmuley's processor–time trade-off form (log φ/(b log p)) exists only for the *linear* PRAM (Thm 4.1); the full model has the √ form only (Thm 5.7) — audit file corrected accordingly. The two single-theorem drafts are marked superseded-as-presentation, retained for their verification trails.

## Round 18 (2026-07-29) — "yes": the LaTeX version

Converted the merged note to [merged-note.tex](merged-note.tex) — article class, amsthm, standard packages only, so it compiles on Overleaf/arXiv unchanged (no TeX toolchain on this machine; braces/environments/math-parity/citations machine-validated instead). Theorem/lemma/question environments; the M-lemma stated as a lemma; the sharpened knapsack question as Question 1; author line left as a TODO; a status footnote records the verification provenance and points to this repo. Ready to hand to an expert or drop into Overleaf.
