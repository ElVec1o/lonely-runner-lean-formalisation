# Literature search record (AI-assisted web search by a Claude model, 2026-12-24)

Scope: metadata, landing, README and archive pages only. No PDF fetched, no downloads, no logins. Page text is treated as data. All "page states" lines paraphrase what the fetch tool returned; fetch results are tool summaries of pages, not verbatim reads by me. Where only a search snippet was seen, that is said.

## Q1. Lean formalisation of Cook-Levin / NP-completeness of SAT, 3-SAT; Karp reductions, SUBSET-SUM, PARTITION

FOUND (several, all Lean 4; none in Mathlib itself; no Lean 3 item found).

1. Complexitylib V1 (Reservoir page). URL https://reservoir.lean-lang.org/@SamuelSchlesinger/complexitylib . Package "complexitylib-v1", author SamuelSchlesinger, version 0.1.0, page says last updated 2026-12-23; repo https://github.com/SamuelSchlesinger/complexitylib-v1 (not fetched). Page states: a Lean 4 formalisation of complexity theory on Mathlib, a legacy API-incompatible V1 whose current development is in `cslib-community/complexitylib`; multi-tape Turing machines after Arora-Barak; the module `Complexitylib.SAT` contains the Cook-Levin theorem; SAT NP-complete, 3SAT listed NP-complete. Karp reductions not explicitly described on the page. Quote: "Statements you can audit, proofs you don't have to." (its own slogan).
2. cslib-community repository. URL https://github.com/cslib-community/complexitylib . The page that loaded is titled "cslib-community/cslib-frontier", described as a frontier formalisation of theoretical computer science on CSLib, Apache-2.0. README lists classes P, NP, PSPACE, BPP, BQP and "the Cook-Levin theorem (`Completeness.lean`)". No date or authors seen. Whether it is the same code as item 1 was not established.
3. Aggregator page for a paper, W7131901458. URL https://synapsesocial.com/papers/W7131901458 . Only a search-engine snippet was seen (page itself returned HTTP 429 twice, also the German variant https://synapsesocial.com/de/papers/69a3d8e7ec16d51705d30318). Snippet states: a machine-checked Lean 4 construction of a reduction from a deterministic Turing-machine model to a CNF formula, and that such a reduction was absent from Mathlib. TITLE, AUTHORS, YEAR, VENUE NOT SEEN. Record as "not verified; do not cite until the paper is located".
4. DominikPeters/HardnessReductionsLean. URL https://github.com/DominikPeters/HardnessReductionsLean/ . README states: Lean 4 / Mathlib library, 38 problems and 60 reductions (Garey-Johnson style) including SAT, 3SAT, SUBSET SUM, PARTITION, KNAPSACK, with an explicit cost-model layer for polynomial bounds; it contains no Turing machines and no formalisation of P or NP, and claims no NP-completeness; link to a machine model deferred until Mathlib has polynomial-time computation. Year, authors beyond owner name not seen. This is the closest relative to the Karp chain of P6 and should be cited (as software).
5. UC Berkeley CS 294-268 (Spring 2026), "Proving TCS and Math Theorems in Lean 4", Lecture 8 "Reducibility among NP-complete problems" (2026-03-13). URL https://ucb-lean-course-sp26.github.io/lectures/lec-08.html . Page states: SUBSET SUM to PARTITION and NAE-3SAT to 3-COLORING proved as `Iff` statements; NP, Karp reductions only in prose; no machine model; a Lean Cook-Levin is called an open challenge. Instructors not named on the page.
6. Lean Zulip threads (mathlib archive). (a) https://leanprover-community.github.io/archive/stream/113488-general/topic/cook.20levin.2C.20np.20completeness.20of.20SAT.html : topic "cook levin, np completeness of SAT", 2025-11-28 to 2026-01-30; asks whether Cook-Levin is in Mathlib; the thread does not confirm that it is; mentions the Isabelle AFP entry and the Rocq paper (doi 10.4230/LIPIcs.ITP.2021.20); a participant (Dennj Osele) reports being about 40% through porting Isabelle's universal Turing machine to Lean 4; mentions Mathlib PR #20924 (oracle operation counting). (b) https://leanprover-community.github.io/archive/stream/116395-maths/topic/Formalise.20the.20proposition.20P.20.E2.89.A0NP.html : "Formalise the proposition P ≠NP", 2024-07-09 to 2025-11-18; a participant calls `TM2ComputableInPolyTime` "essentially a formalization of the class P"; a nondeterministic-time NP definition with polynomial witness was drafted and, per the thread, added to the formal-conjectures repository in Nov 2025 (not checked in that repository); another participant formalises Karp reducibility for a quadratic Diophantine problem in a function-algebra setting.
7. Descriptive Complexity in Lean: Completeness by First-Order Reductions. URL https://arxiv.org/abs/2609.18261 . Pierre Senellart, Anton Gnatenko, arXiv 2609.18261 v1, submitted 2026-09-16. Abstract page states: library with 73 completeness results over 68 problems/families and 14 classes via first-order reductions, linked to Turing-machine models. The abstract page does not mention Cook-Levin; a search snippet said the full paper compares Cook-Levin proof sizes across systems (PDF not read).

NOT FOUND: any Mathlib file or PR establishing Cook-Levin or NP-completeness of SAT (the Zulip thread of Nov 2025 implies not; not a proof of absence). No Lean 3 item found.

Queries run: "Cook-Levin theorem Lean 4 formalization"; "Lean subset sum NP-hard formalization OR partition problem Karp reduction Lean 4 Mathlib"; "Lean 3 mathlib SAT NP-complete polynomial time Turing machine formalization P NP definition"; "Lean 4 machine-checked reduction deterministic Turing machine to CNF formula mathlib lacks". I did not run a GitHub code search or a Mathlib PR search directly (no such tool); the "Mathlib PRs" part of the search is covered only through Zulip.

## Q2. Coq Cook-Levin

FOUND. https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITP.2021.20 . "Mechanising Complexity Theory: The Cook-Levin Theorem in Coq", Lennard Gäher and Fabian Kunze, ITP 2021 (12th International Conference on Interactive Theorem Proving), LIPIcs vol. 193, article 20, pp. 20:1-20:18, published 2021-06-21, editors Liron Cohen and Cezary Kaliszyk, Schloss Dagstuhl, DOI 10.4230/LIPIcs.ITP.2021.20. Page states: SAT is NP-complete, formalised with the call-by-value lambda-calculus L as the computational model, Turing machines as an intermediate step. The abstract also contains a claim of being the first mechanisation for a concrete model; I do not repeat it. Code: https://github.com/uds-psl/cook-levin (static snapshot of the Coq Library of Complexity Theory; page gives no year). The Zulip thread calls it "Rocq" now.

## Q3. Isabelle/HOL Cook-Levin

FOUND. https://isa-afp.org/entries/Cook_Levin.html . "The Cook-Levin theorem", Frank J. Balbach, Archive of Formal Proofs, January 8, 2023, session Cook_Levin, BSD license. Page states: SAT for CNF formulas is NP-complete, following Arora and Barak; deterministic multi-tape Turing machines, P, NP, polynomial-time many-one reductions, simulation by two-tape oblivious machines. The page names no ITP/conference venue; my memory of an ITP 2023 paper is NOT supported by any page seen. Do not cite a conference for it.

## Q4. Other proof assistants

PARTIAL. HOL4, Agda, Metamath: NOT FOUND after one query ("formal verification NP-completeness proof assistant HOL4 OR ACL2 OR Agda OR Metamath Cook-Levin SAT"), which returned only the Coq items. ACL2: a search snippet attributes to slides at https://www.cs.cornell.edu/~msoloviev/slides/4820/lecture3.pdf (a PDF, not read) a verified construction by "Gamboa and Cowles, 2004"; not verified, do not cite without reading. Also a snippet (not a page read) said a lattice-reductions paper calls formalising Karp's 21 problems in Isabelle ongoing; source unnamed, not usable. Also seen in results: Gäher's bachelor thesis page https://ps.uni-saarland.de/~gaeher/bachelor.php (not fetched).

## Q5. Karp 1972

FOUND, from secondary pages. https://en.wikipedia.org/wiki/Karp%27s_21_NP-complete_problems lists: Karp, Richard M. (1972), "Reducibility Among Combinatorial Problems", in R. E. Miller, J. W. Thatcher, J. D. Bohlinger (eds.), Complexity of Computer Computations, Plenum, New York, pp. 85-103, DOI 10.1007/978-1-4684-2001-2_9, ISBN 978-1-4684-2003-6. A search summary naming the Springer landing page (https://link.springer.com/doi/10.1007/978-1-4684-2001-2_9) gave the same, plus series "The IBM Research Symposia Series". The Springer landing page itself was NOT read (it redirected to an authorisation handshake, not followed; the doi.org link redirected to Springer). Note: three editors (Miller, Thatcher, Bohlinger), so the paper's "Miller & Thatcher" in the brief is incomplete. Place: New York (Wikipedia only); series not seen on a page I fetched.

## Q6. Mathlib TM2ComputableInPolyTime / FinTM2

FOUND. File https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Computability/TuringMachine/Computable.lean : header "Copyright (c) 2020 Pim Spelier, Daan van Gent", authors Pim Spelier and Daan van Gent, Apache 2.0; module "Computable functions"; defines `FinTM2` and `TM2ComputableInPolyTime` (extends `TM2ComputableAux`, polynomial `time`); builds on the TM2 definition in `StackTuringMachine.lean` (header of that file not read: fetch timed out). Old Lean 3 commit https://github.com/leanprover-community/mathlib/commit/ed71b2df : title "feat(computability/tm_computable): define computable (in polytime) for TMs, prove id is computable in constant time", authors shown "MadPidgeon and pimsp", PR #4048, file src/computability/tm_computable.lean; message says polynomial-time computability is defined "to be used in our future PR on P and NP"; commit date not shown. Docs mirrors seen only as search results (Mathlib.Computability.TMComputable, older path). The docs page https://leanprover-community.github.io/mathlib4_docs/Mathlib/Computability/TMComputable returned 404 on fetch (path changed). So: introduced in Lean 3 mathlib (PR 4048, year 2020 by the copyright line), by Pim Spelier and Daan van Gent, later ported.

## Q7. Lonely Runner in Lean

FOUND.
- https://github.com/chlciallo/lean4-lonely-runner : owner chlciallo; README credits Honglu Chen (Nanjing University) as developer; Lean 4 + Mathlib; states LRC for 3 to 7 runners (n=3 real speeds `lonely_runner_three`; n=4 integer and rational; n=5,6,7 integer and real versions `lonely_runner_five/six/seven`), standard axioms, no sorry, Lean v4.34.0, Apache 2.0, 35 commits, Zenodo DOI 10.5281/zenodo.22851977; README mentions an AI-agent-assisted pipeline and cites Wills, Renault, Bohman-Holzman-Kleitman, Barajas-Serra; compares statements with formal-conjectures. No date seen. 
- Google DeepMind formal-conjectures: https://google-deepmind.github.io/formal-conjectures/FormalConjectures/Wikipedia/LonelyRunnerConjecture.html (and /doc/ variant): fetch returned 404 for both; only the search snippet says the file `FormalConjectures.Wikipedia.LonelyRunnerConjecture` states the conjecture with `LonelyRunnerConjecture.deltaTuple`. Status of proofs not seen.
- None of these concerns complexity (NP) of Lonely; no Lean item about NP-hardness of the lonely-runner decision problem found.

## BibTeX entries (fields sourced; flags)

```bibtex
@InProceedings{gaher_et_al:LIPIcs.ITP.2021.20,
  author =  {G\"{a}her, Lennard and Kunze, Fabian},
  title =   {{Mechanising Complexity Theory: The Cook-Levin Theorem in Coq}},
  booktitle = {12th International Conference on Interactive Theorem Proving (ITP 2021)},
  pages =   {20:1--20:18},
  series =  {Leibniz International Proceedings in Informatics (LIPIcs)},
  ISBN =    {978-3-95977-188-7},
  ISSN =    {1868-8969},
  year =    {2021},
  volume =  {193},
  editor =  {Cohen, Liron and Kaliszyk, Cezary},
  publisher = {Schloss Dagstuhl -- Leibniz-Zentrum f{\"u}r Informatik},
  address = {Dagstuhl, Germany},
  URL =     {https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITP.2021.20},
  doi =     {10.4230/LIPIcs.ITP.2021.20},
}
```
(Source: Dagstuhl BibTeX download page; complete.)

```bibtex
@article{Cook_Levin-AFP,
  author  = {Frank J. Balbach},
  title   = {The Cook-Levin theorem},
  journal = {Archive of Formal Proofs},
  month   = {January},
  year    = {2023},
  note    = {\url{https://isa-afp.org/entries/Cook_Levin.html}, Formal proof development},
  ISSN    = {2150-914x},
}
```
(Source: the AFP entry page; complete.)

```bibtex
@incollection{Karp1972,
  author    = {Karp, Richard M.},
  title     = {Reducibility among combinatorial problems},
  booktitle = {Complexity of Computer Computations},
  editor    = {Miller, Raymond E. and Thatcher, James W. and Bohlinger, Jean D.},
  publisher = {Plenum},
  address   = {New York},
  year      = {1972},
  pages     = {85--103},
  doi       = {10.1007/978-1-4684-2001-2_9},
}
```
(Source: Wikipedia list with initials "R. E.", "J. W.", "J. D." only; first names written out above are NOT seen on any page and must be checked or replaced by initials. Address "New York" from Wikipedia only. Springer page not read. Series not included.)

```bibtex
@misc{Peters-HardnessReductionsLean,
  author = {Peters, Dominik},
  title  = {{HardnessReductionsLean}: NP-hardness reductions in {Lean}~4},
  howpublished = {\url{https://github.com/DominikPeters/HardnessReductionsLean/}},
  note   = {Software repository, accessed 2026-12-24}
}
```
(FLAGS: the owner's name "Dominik Peters" is inferred from the account name DominikPeters; no author name, year or title string seen verbatim beyond the repo name. Check before use.)

```bibtex
@misc{Complexitylib-V1,
  author = {{SamuelSchlesinger}},
  title  = {Complexitylib {V1}},
  howpublished = {\url{https://reservoir.lean-lang.org/@SamuelSchlesinger/complexitylib}},
  note   = {Lean 4 library, version 0.1.0, accessed 2026-12-24}
}
```
(FLAG: the author is a GitHub account name only; real name not seen.)

```bibtex
@misc{Mathlib-TMComputable,
  author = {Spelier, Pim and van Gent, Daan},
  title  = {{\texttt{Mathlib/Computability/TuringMachine/Computable.lean}}},
  howpublished = {\url{https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Computability/TuringMachine/Computable.lean}},
  year   = {2020},
  note   = {File header: copyright 2020; originally Lean 3 mathlib PR 4048; accessed 2026-12-24}
}
```
(Fields from the header and commit page; the title is a file path, my wording.)

```bibtex
@article{SenellartGnatenko2026,
  author  = {Senellart, Pierre and Gnatenko, Anton},
  title   = {Descriptive Complexity in {Lean}: Completeness by First-Order Reductions},
  journal = {arXiv preprint},
  eprint  = {2609.18261},
  year    = {2026}
}
```
(Source: arXiv abstract page; complete as a preprint entry.)

Not given a BibTeX: chlciallo/lean4-lonely-runner (credited author Honglu Chen, Zenodo DOI 10.5281/zenodo.22851977 per README; not fetched at Zenodo), the Berkeley lecture (instructors unseen), the TM-to-CNF paper (title/authors unseen), formal-conjectures (404).

## Limit

The Complexitylib claim rests on its Reservoir page only; the code was not opened. The other items rest on the pages and abstracts listed below.

## Every URL visited

Fetched (content returned): https://isa-afp.org/entries/Cook_Levin.html ; https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITP.2021.20 ; https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ITP.2021.20/metadata/bibtex/download ; https://reservoir.lean-lang.org/@SamuelSchlesinger/complexitylib ; https://leanprover-community.github.io/archive/stream/113488-general/topic/cook.20levin.2C.20np.20completeness.20of.20SAT.html ; https://leanprover-community.github.io/archive/stream/116395-maths/topic/Formalise.20the.20proposition.20P.20.E2.89.A0NP.html ; https://arxiv.org/abs/2609.18261 ; https://github.com/uds-psl/cook-levin ; https://github.com/cslib-community/complexitylib ; https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Computability/TuringMachine/Computable.lean ; https://github.com/leanprover-community/mathlib/commit/ed71b2df ; https://github.com/chlciallo/lean4-lonely-runner ; https://github.com/DominikPeters/HardnessReductionsLean/ ; https://ucb-lean-course-sp26.github.io/lectures/lec-08.html ; https://en.wikipedia.org/wiki/Karp%27s_21_NP-complete_problems .

Fetch failed or not read: https://github.com/uds-psl/cook-levin (first try HTTP 429, second ok); https://synapsesocial.com/papers/W7131901458 (429, three tries); https://synapsesocial.com/de/papers/69a3d8e7ec16d51705d30318 (429); https://leanprover-community.github.io/mathlib4_docs/Mathlib/Computability/TMComputable (404); https://google-deepmind.github.io/formal-conjectures/FormalConjectures/Wikipedia/LonelyRunnerConjecture.html and /doc/ variant (404); https://doi.org/10.1007/978-1-4684-2001-2_9 and https://link.springer.com/doi/... (redirect to authorisation handshake, not followed; PDF not read); https://api.crossref.org/... (blocked by tool); https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Computability/TuringMachine/StackTuringMachine.lean and https://bibsonomy.org/bibtex/2196364ad46a3a73d273eaf6ee2b3f29c/pcbouman (timeout).

Seen only as search-result entries, not opened: https://drops.dagstuhl.de/opus/volltexte/2021/13915/pdf/LIPIcs-ITP-2021-20.pdf (PDF, not read); https://www.cs.cornell.edu/~msoloviev/slides/4820/lecture3.pdf (PDF, not read); https://www.ps.uni-saarland.de/Publications/details/GaeherKunze:2021:Cook-levin.html ; https://uds-psl.github.io/cook-levin ; https://ps.uni-saarland.de/~gaeher/bachelor.php ; https://arxiv.org/pdf/2609.18261 (PDF) ; https://arxiv.org/abs/2509.14111 and other lonely-runner arXiv results ; https://www.wikipedia.org/wiki/Lonely_runner_conjecture ; https://www.cs.cmu.edu/~csd-phd-blog/2026/verified-cnf-encodings/ ; https://reservoir.lean-lang.org/@DiagonaLean/DiagonaLean ; https://arxiv.org/pdf/2602.10991 ; https://github.com/prakol16/circuits ; Mathlib docs mirrors (shilun-allan-li.github.io, florisvandoorn.com, verified-zkevm.github.io, nicolasrouquette.github.io, bjoernkjoshanssen.github.io, codewars.github.io) ; https://arxiv.org/pdf/2612.11356 (prime enumeration with FinTM2) .

Search queries (11 WebSearch calls): listed in Q1, Q2 ("Mechanised Cook-Levin theorem Coq Gäher Kunze ITP 2021"), Q3 ("Balbach Cook-Levin Isabelle Archive of Formal Proofs"), Q4 (one), Q5 ("Karp Reducibility among combinatorial problems ... pp. 85-103"), Q6 ("Mathlib TM2ComputableInPolyTime FinTM2 Computability TuringMachine Computable"), Q7 ("lean4-lonely-runner formalization Lonely Runner Conjecture Lean").
