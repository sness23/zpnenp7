# zpnenp7 — Langlands · P vs NP · GCT · Subset Sum

Complete written record of a research conversation (2026-07-08 → 2026-07-10) that started with a simple question — *"has anyone connected the Langlands program to P ≠ NP?"* — and ended with a well-scoped open research problem about unconditional lower bounds for knapsack in an algebraic model of computation.

## The arc in one paragraph

No one has connected Langlands to P vs NP directly, but Geometric Complexity Theory (GCT) is the one program that imports Langlands-grade mathematics into complexity theory. Asked whether GCT connects to Subset Sum, the investigation found that nobody has aimed GCT *at* Subset Sum — but Subset Sum's family repeatedly attacks GCT: the program's own obstruction candidates (Kronecker, plethysm, Littlewood–Richardson coefficients) are knapsack-type lattice-point counting problems exhibiting knapsack's exact phase diagram of easy/hard regimes. Three more threads emerged: subset-sum axioms as the canonical hard instances of algebraic proof complexity (the other road to VP≠VNP), quantum complexity results (#BQP/QMA), and — deepest of all — Mulmuley's pre-GCT parametric complexity theory, where Carstensen's 1983 exponential-breakpoint theorem for parametric knapsack sits one "bitsize-hardening" lemma away from an unconditional knapsack lower bound in the PRAM-without-bit-operations model.

## Files

| File | Contents |
|---|---|
| [NARRATIVE.md](NARRATIVE.md) | Chronological account of the whole conversation: each question, what was searched, what was found, what was corrected |
| [FINDINGS.md](FINDINGS.md) | Consolidated findings — all six threads, with the hardness-zoo and knapsack-phase-diagram tables |
| [DEEP-DIVE-CARSTENSEN-MULMULEY.md](DEEP-DIVE-CARSTENSEN-MULMULEY.md) | The primary-source verification work: Mulmuley's Theorem 3.3 verbatim, the ε-approximate-knapsack plot twist, the Carstensen access saga, the bitsize-hardening precedent, the geometric dictionary |
| [OPEN-PROBLEMS.md](OPEN-PROBLEMS.md) | Six candidate research questions, with #1 (the Mulmuley–Shah hardening for knapsack) fully scoped |
| [TECHNIQUE-MULMULEY-SHAH.md](TECHNIQUE-MULMULEY-SHAH.md) | Full-text extraction of the Mulmuley–Shah bitsize-hardening technique: the construction mechanism by mechanism, the transferable template, what breaks for knapsack, and the reading checklist for Carstensen 1983 |
| [CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md) | **The payoff**: Carstensen's paper obtained and verified — her knapsack construction is natively poly-bitsize (Corollary 3), so the "one lemma" of open problem #1 was already proved in 1983; the unconditional PRAM lower bound is assembled modulo write-up caveats |
| [DRAFT-KNAPSACK-PRAM-NOTE.md](DRAFT-KNAPSACK-PRAM-NOTE.md) | **The write-up**: paper-style draft of the theorem (Carstensen Cor. 3 + Mulmuley Thm 3.3 ⇒ unconditional m^{1/4} bound for exact knapsack), with the M-bookkeeping lemma, the Def-3.1 fit, the completed novelty sweep, and the ART_n successor problem |
| [ART-N-BITSIZE.md](ART-N-BITSIZE.md) | **The second result**: the ART_n/SqOpt accounting — φ = 2ⁿ−1 exactly at bitsize O(n), unconditional √n PRAM bound (the method's maximum rate), and the structural finding that the √-barrier = quadratic-linearization cost |
| [AUDIT-MULMULEY-THM33.md](AUDIT-MULMULEY-THM33.md) | Proof audit of Mulmuley §§4–5: the quantifier chain traced, each Def-3.1 ingredient located at its consumption point, no hidden assumptions — both results upgraded from statement-level to proof-audited |
| [MERGED-NOTE.md](MERGED-NOTE.md) | **Presentation of record**: the consolidated paper-style draft — model + transfer theorem once, Theorems A (knapsack, m^{1/4}) and B (SqOpt, √n), the linearization analysis of the √-barrier, discussion and open problems |
| [merged-note.tex](merged-note.tex) | LaTeX version of the above (standard packages only — compiles on Overleaf/arXiv as-is; no TeX toolchain on this machine, structure machine-validated) |
| [BIBLIOGRAPHY.md](BIBLIOGRAPHY.md) | Every source used, organized by thread, with access notes |

## Related artifacts (outside this repo)

- **Research vault** (the living version, Obsidian-style, 13 interlinked notes): `~/data/vaults/zpnenp/` — start at `INDEX.md`
- **Original single-page survey**: `~/data/vaults/docs/ANALYSIS-gct-subset-sum-langlands.md`
- **Session log**: `~/data/vaults/log/LOG-2026-07-10.md`

## Status

- All factual claims verified against primary sources (arXiv/journal full texts grepped where noted); three early hunches were wrong and are documented as corrections, not silently fixed.
- **Former blocking item — RESOLVED 2026-07-13**: Carstensen, "Complexity of some parametric integer and network programming problems," *Mathematical Programming* 26:64–75 (1983), DOI [10.1007/BF02591893](https://doi.org/10.1007/BF02591893) — full text obtained and verified (`carstensen1983.pdf`). Result: her knapsack construction is **natively poly-bitsize**; the hardening open problem #1 asked for was already in her Corollary 3. See [CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md).
