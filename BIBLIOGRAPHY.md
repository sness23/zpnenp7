# Bibliography

Every source used in the investigation, organized by thread. ✓ = full text obtained and grepped during the investigation.

## Langlands / GCT background

- Mulmuley–Sohoni, *GCT I: An Approach to the P vs. NP and Related Problems*, SIAM J. Comput. 2001 — https://epubs.siam.org/doi/10.1137/S009753970038715X
- Mulmuley, *On P vs. NP, GCT, and the Flip I* — https://arxiv.org/abs/0709.0748
- Mulmuley, *GCT VI: the flip via saturated and positive integer programming* — https://arxiv.org/abs/0704.0229
- Mulmuley, *On P vs. NP, GCT, and the Riemann Hypothesis* — https://arxiv.org/abs/0908.1936
- Mulmuley, *The GCT program toward the P vs. NP problem*, CACM 2012 — https://dl.acm.org/doi/10.1145/2184319.2184341
- Bürgisser–Ikenmeyer–Panova, *No occurrence obstructions in GCT*, FOCS 2016 / JAMS 2019 — https://arxiv.org/abs/1604.06431
- Ikenmeyer–Panova, *Rectangular Kronecker coefficients and plethysms in GCT* — https://arxiv.org/abs/1512.03798
- Dörfler–Ikenmeyer–Panova, *Multiplicity obstructions are stronger than occurrence obstructions*, ICALP 2019 / SIAGA 2020 — https://arxiv.org/abs/1901.04576
- *GCT for product-plus-power* — https://arxiv.org/abs/2211.07055
- *Orbit closures, stabilizer limits and intermediate G-varieties* — https://arxiv.org/abs/2309.15816
- Hidden subgroup problem survey — https://arxiv.org/abs/1008.0010
- Wigderson, *Interactions of Computational Complexity Theory and Mathematics* — https://arxiv.org/abs/1710.09780
- GCT overview — https://en.wikipedia.org/wiki/Geometric_complexity_theory

## Structure-constant hardness (Thread 1)

- Narayanan, *Kostka numbers and LR coefficients are #P-complete* — https://arxiv.org/abs/math/0501176 (binary case #P-hard via **Knapsack**)
- Ikenmeyer–Mulmuley–Walter, *On vanishing of Kronecker coefficients* ✓ — https://arxiv.org/abs/1507.02955 (NP-hard via **3D Matching**; also the efficient-holes positive result)
- Fischer–Ikenmeyer, *The computational complexity of plethysm coefficients* ✓ — https://arxiv.org/abs/2002.00788 (NP-hard via **2D X-Ray tomography**; Gardner–Gritzmann–Prangenberg 1999 for the tomography hardness)
- Ikenmeyer–Pak–Panova, *Positivity of the S_n characters is as hard as PH*, SODA 2023 / IMRN 2024 ✓ — https://arxiv.org/abs/2207.05423 (C₌P/PP-complete via **#CircuitSAT → #3DM → #4DM → #SetPartition**)
- Pak–Panova, *On the complexity of computing Kronecker coefficients* — https://arxiv.org/abs/1404.0653 (bounded-row positivity in O(log N))
- Pak–Panova, *Breaking down the reduced Kronecker coefficients* — https://arxiv.org/abs/2003.11398
- Ikenmeyer–Panova(+), *All Kronecker coefficients are reduced Kronecker coefficients*, Forum Math. Pi — https://arxiv.org/abs/2305.03003
- Ikenmeyer–Pak, *What is in #P and what is not?*, FOCS 2022
- Panova, *Complexity and asymptotics of structure constants* — https://arxiv.org/abs/2305.02553
- Panova, *Computational Complexity in Algebraic Combinatorics* — https://arxiv.org/abs/2306.17511

## Polytopes / asymptotics (Thread 2)

- Bürgisser–Christandl–Mulmuley–Walter, *Membership in moment polytopes is in NP ∩ coNP*, SICOMP 2017 — https://arxiv.org/abs/1511.03675
- Christandl–Doran–Walter, *Computing multiplicities of Lie group representations*, FOCS 2012 — https://arxiv.org/abs/1204.4379 (bounded rank in P via Barvinok)
- *Plethysm and lattice point counting* — https://arxiv.org/abs/1408.5708
- *The Newton polytope of the Kronecker product* — https://arxiv.org/abs/2311.10276
- *Moment cone membership for quivers in strongly polynomial time* — https://arxiv.org/abs/2303.14821

## Algebraic proof complexity (Thread 3)

- Grochow–Pitassi, *Circuit complexity, proof complexity, and PIT* (IPS), JACM 2018 — https://arxiv.org/abs/1404.3820
- Forbes–Shpilka–Tzameret–Wigderson, *Proof complexity lower bounds from algebraic circuit complexity*, CCC 2016 / ToC 2021 — https://theoryofcomputing.org/articles/v017a010/
- Alekseev–Grigoriev–Hirsch–Tzameret, *Semi-algebraic proofs, IPS lower bounds, and the τ-conjecture* (Binary Value Principle), STOC 2020 / SICOMP — https://arxiv.org/abs/1911.06738
- Govindasamy–Hakoniemi–Tzameret, constant-depth multilinear IPS, FOCS 2022
- Hakoniemi–Limaye–Tzameret, *Functional lower bounds in algebraic proofs*, STOC 2024 — https://eccc.weizmann.ac.il/report/2024/079/ ; extension: https://arxiv.org/abs/2412.20114
- *New bounds for IPS in positive characteristic* — https://arxiv.org/abs/2506.16397 ; Behera–Limaye–Ramanathan–Srinivasan, ICALP 2025
- Chatterjee et al., *IPS lower bounds for formulas and sums of ROABPs*, FSTTCS 2025 — https://arxiv.org/abs/2507.09515

## Parametric complexity / proto-GCT (Thread 5)

- Mulmuley, *Lower Bounds in a Parallel Model without Bit Operations*, SIAM J. Comput. 28(4):1460–1509 (1999) ✓ — free mirror: https://brunoloff.wordpress.com/wp-content/uploads/2015/02/mulmuley.pdf
- **Carstensen, P.J.**, *Complexity of some parametric integer and network programming problems*, Math. Programming 26(1):64–75 (1983) — DOI 10.1007/BF02591893 ✓ ⟵ **obtained 2026-07-13** (formerly the blocking document); archived as `carstensen1983.pdf` (repo + vault `papers/`); construction verified in [CARSTENSEN-1983-VERIFIED.md](CARSTENSEN-1983-VERIFIED.md) — key formulas checked visually against the PDF (OCR mangles exponents; pp. 68–69, 72–73)
- **Carstensen, P.J.**, *The Complexity of Some Problems in Parametric Linear and Combinatorial Programming*, PhD thesis, Univ. Michigan, 1983; advisor Katta G. Murty — Deep Blue handle 2027.42/159350 (**UM-restricted**; ProQuest order #8314249)
- Mulmuley–Shah, *A lower bound for the shortest path problem*, CCC 2000 (pp. 14–21) / JCSS 63(2):253–267 (2001) ✓ — author copy (full 15-page JCSS version; PDF metadata falsely reports 6 pages — use pdftotext): https://people.cs.uchicago.edu/~pradyut/papers/path.pdf (the bitsize-hardening precedent: φ(n, O(log³n)) = n^Ω(log n); technique extracted in [TECHNIQUE-MULMULEY-SHAH.md](TECHNIQUE-MULMULEY-SHAH.md))
- Shah, *Lower Bounds for Parallel Computation*, PhD thesis, U. Chicago, 114 pp. ✓ — https://people.cs.uchicago.edu/~pradyut/papers/thesis.pdf (no knapsack content — confirms the hardening was never attempted)
- Mulmuley–Shah, *A lower bound on computing blocking flows in graphs*, tech report ✓ — https://people.cs.uchicago.edu/~pradyut/papers/blocking.pdf
- Gajjar–Radhakrishnan, *Parametric shortest paths in planar graphs* ✓ — https://arxiv.org/abs/1811.05115 (states the φ(n,∞) vs φ(n, O(log³n)) history; planar extension; explicit PRAM claim)
- **Hrubeš–Yehudayoff**, *Shadows of Newton Polytopes*, CCC 2021 / Israel J. Math 2023 ✓ — https://users.math.cas.cz/~hrubes/PDFs/BirkNew4.pdf ; https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CCC.2021.9 (Thm 1.4: σ/2 ≤ β ≤ σ−1 formalizes the shadow dictionary; ART_n: 2ⁿ shadow in dim 3n; **explicitly avoids Mulmuley's bitsize parameter** — footnotes 2–3; closest prior art to the draft note)
- Grochow, *Unifying Known Lower Bounds via Geometric Complexity Theory* ✓ — https://arxiv.org/abs/1304.6333 (co-cites both; no knapsack content) ; his CSC 2429 Lecture #8 scribe notes (Toronto, 2014-03-12) ✓ — https://www.cs.toronto.edu/~toni/Courses/PvsNP/Lectures/lecture8.pdf (no knapsack content)
- Aissi–McCormick–Queyranne, *Faster algorithms for parametric global minimum cuts*, IPCO 2020 ✓ — https://arxiv.org/abs/1911.11847 (co-cites both; algorithms only)
- Pellissier–Seiller, *Unifying lower bounds for algebraic machines, semantically* ✓ — https://arxiv.org/abs/1811.06787 ; 2020 version: https://arxiv.org/abs/2002.10888
- Murty, *Computational complexity of parametric linear programming*, Math. Prog. 19:213–219 (1980)
- Zadeh, mincost-flow parametric construction (cited as [57] in Mulmuley)
- Ibarra–Kim, *Approximation algorithms for certain scheduling problems*, Math. Oper. Res. 3:197–204 (1978) (= ref [20] in Mulmuley; ε-approx knapsack ∈ SP)
- 2025 survey of linear-parametric optimization ✓ — https://arxiv.org/abs/2501.11544 (§4.5.1: Carstensen's knapsack bounds; §4.1–4.2: shortest path/mincut history)
- Giudici–Halffmann–Ruzika–Thielen, *Approximation schemes for the parametric knapsack problem*, IPL 2017 ✓ — https://www.sciencedirect.com/science/article/abs/pii/S0020019016301843
- Holzhauser–Krumke, *An FPTAS for the knapsack problem with parametric weights* ✓ — https://arxiv.org/abs/1703.06048
- Röglin, *Smoothed analysis of Pareto curves in multiobjective optimization* ✓ — https://arxiv.org/abs/2010.11064 (the pᵢ=wᵢ=2ⁱ exponential-Pareto example)
- Disser et al., *Exponential lower bounds for many pivot rules for the simplex method* ✓ — https://arxiv.org/abs/2403.04886 (modern shadow constructions; coefficient blow-up acknowledged)
- **Excluded**: arXiv:2506.12080 (spin-glass "knapsack lower bound," AIMS Math 2025) — not mainstream complexity theory

## Quantum (Thread 6)

- Bravyi–Chowdhury–Gosset–Havlíček–Zhu, *Quantum complexity of the Kronecker coefficients*, PRX Quantum 5, 010329 (2024) — https://arxiv.org/abs/2302.11454
- *A remark on the quantum complexity of the Kronecker coefficients* (#BQP; plethysms) — https://arxiv.org/abs/2307.02389 ; journal: https://dl.acm.org/doi/10.1145/3762673
- *Polynomial time classical vs quantum algorithms for representation-theoretic multiplicities*, Comput. Complexity 2025 — https://arxiv.org/abs/2502.20253

## Schubert frontier (Thread 6)

- Pak–Robichaux, *Vanishing of Schubert coefficients* (AM∩coAM under GRH) — https://arxiv.org/abs/2412.02064
- Pak–Robichaux, *Vanishing of Schubert coefficients in probabilistic polynomial time* — https://arxiv.org/abs/2509.16467
- Pak–Robichaux–Xu, Gromov–Witten invariants in AM under GRH (2025); Pak's research page: https://www.math.ucla.edu/~pak/papers/research.htm

## Fine-grained (Thread 6)

- Abboud–Bringmann–Hermelin–Shabtay, *SETH-based lower bounds for Subset Sum and Bicriteria Path* — https://arxiv.org/abs/1704.04546
- Barba–Cardinal–Iacono–Langerman–Ooms–Solomon, *Subquadratic algorithms for algebraic generalizations of 3SUM* — https://arxiv.org/abs/1612.02384

## Reading-list anchors

- Aaronson, *P ≟ NP* (121-pp. survey), in *Open Problems in Mathematics* (Nash–Rassias eds., 2016) — https://www.scottaaronson.com/papers/pnp.pdf
- Landsberg, *Geometry and Complexity Theory*, Cambridge Studies in Advanced Mathematics 169 (2017); free draft: https://people.tamu.edu/~jml/simonsclass.pdf
- Bürgisser, *Completeness classes in algebraic complexity theory* (2024 survey) — https://arxiv.org/abs/2406.06217
- Frenkel, *Lectures on the Langlands Program and Conformal Field Theory* — https://math.berkeley.edu/~frenkel/houches.pdf

## Watch list (found, not vetted)

- https://arxiv.org/abs/2509.10069 — Field-independent Kronecker-plethysm isomorphisms
- https://arxiv.org/abs/2511.22856 — "Algebraic Obstructions and the Collapse of Elementary Structure in the Kronecker Problem" (quality unassessed)
