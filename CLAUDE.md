# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A pure-documentation repository — no code, no build system, no tests. It is the complete written record of a research investigation (2026-07-08 → 2026-07-10) into connections between the Langlands program, P vs NP, Geometric Complexity Theory (GCT), and Subset Sum, culminating in a scoped open problem: hardening Carstensen's 1983 parametric-knapsack construction to get an unconditional lower bound via Mulmuley's Theorem 3.3.

## Document architecture

The five files are views of the same investigation, organized differently:

- **README.md** — entry point; one-paragraph arc, file map, status, blocking items.
- **NARRATIVE.md** — chronological: what was asked in each round, what was searched, what was found, what was corrected.
- **FINDINGS.md** — consolidated by *thread* (Thread 0–6); contains the hardness-zoo and knapsack-phase-diagram tables.
- **DEEP-DIVE-CARSTENSEN-MULMULEY.md** — primary-source verification for Thread 5 (Mulmuley 1999 Theorem 3.3 verbatim, the Carstensen access saga, the bitsize-hardening precedent).
- **OPEN-PROBLEMS.md** — six research questions distilled from the threads, ordered by concreteness; #1 (Mulmuley–Shah hardening for knapsack) is the fully scoped one.
- **TECHNIQUE-MULMULEY-SHAH.md** — full-text extraction of the Mulmuley–Shah bitsize-hardening technique (the template for open problem #1), with the reading checklist for Carstensen 1983.
- **CARSTENSEN-1983-VERIFIED.md** — verification of Carstensen's paper against its full text: her Corollary 3 is natively poly-bitsize, resolving open problem #1's lemma.
- **DRAFT-KNAPSACK-PRAM-NOTE.md** — paper-style draft of the resulting theorem (unconditional m^{1/4} PRAM-without-bit-ops bound for exact knapsack), with the completed novelty sweep and the ART_n successor problem.
- **ART-N-BITSIZE.md** — the second result: SqOpt (optimization over ART_n) with exact parametric complexity 2ⁿ−1 at bitsize O(n), the √n PRAM bound, and the linearization explanation of the √-barrier.
- **AUDIT-MULMULEY-THM33.md** — proof audit of Mulmuley §§4–5 upgrading both results to proof-audited applications; contains the ρ ≤ 4μ² intrinsic-bitsize fact.
- **MERGED-NOTE.md** — the consolidated paper-style presentation of record (both theorems, the linearization analysis, discussion); the two single-theorem drafts remain as verification trails.
- **BIBLIOGRAPHY.md** — every source, organized by thread, with access notes.

The **thread numbering (0–6) is shared across FINDINGS.md, BIBLIOGRAPHY.md, and OPEN-PROBLEMS.md** — keep it consistent when editing any of them. NARRATIVE.md is organized by conversation *rounds* instead.

## Editorial conventions

- **Verification standard**: factual claims are checked against primary sources. The ✓ mark (in FINDINGS.md tables and BIBLIOGRAPHY.md) means "full text obtained and grepped during the investigation" — don't add it to a source unless that actually happened.
- **Corrections are preserved, not silently fixed**: wrong early hunches (e.g., "Kronecker NP-hardness reduces from Subset Sum" — it's 3D Matching) stay in the record, explicitly labeled as corrections. Follow this pattern for any future erratum.
- New sources go in BIBLIOGRAPHY.md under the matching thread section, with a link and access note.
- `.claude/settings.local.json` pre-allows WebSearch and WebFetch on arxiv.org / ar5iv.labs.arxiv.org — the verification workflow leans on fetching arXiv full texts.

## Related artifacts outside this repo

- **Living version**: Obsidian-style vault at `~/data/vaults/zpnenp/` (13 interlinked notes, start at `INDEX.md`). This repo is the flat, frozen written record; substantive updates on the topic should be reflected in the vault too.
- Original single-page survey: `~/data/vaults/docs/ANALYSIS-gct-subset-sum-langlands.md`
- Session log: `~/data/vaults/log/LOG-2026-07-10.md`

## Former blocking item (resolved 2026-07-13)

Carstensen, *Math. Programming* 26:64–75 (1983), DOI 10.1007/BF02591893, was obtained and verified — see CARSTENSEN-1983-VERIFIED.md. Her knapsack construction is natively poly-bitsize, so open problem #1's "one lemma" is answered affirmatively by her Corollary 3; what remains are the write-up caveats listed in that file (M-integrality bookkeeping, Theorem 3.3 formatting check, final novelty sweep). The PDF (`carstensen1983.pdf`) is kept in the repo **untracked** — it is Springer-copyrighted, so do not commit or publish it; the durable archive copy lives in the vault's `papers/`.
