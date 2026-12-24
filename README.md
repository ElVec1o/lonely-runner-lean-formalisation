# Polynomial-time soundness, NP membership and NP-hardness for the lonely runner problem in Lean 4, relative to NP on Mathlib's multi-stack Turing machines (finite alphabets)

Author: Vico Bonfioli (GitHub: ElVec1o). Version 1.0.2 (2026-12-24). Not peer reviewed; no human expert has read this paper.
Licence: code Apache-2.0, paper and text CC-BY-4.0 (see `LICENSE.md`).
Earlier versions: 1.0.0, version DOI 10.5281/zenodo.25599223; 1.0.1, version DOI 10.5281/zenodo.25600322. Concept DOI (all versions): 10.5281/zenodo.25599222. The version DOI of 1.0.2 is recorded in a follow-up commit after the deposit.

## What this is

Paper P6: a paper of 16 pages, `paper/paper.pdf` (source `paper/paper.tex`). It describes the Lean 4 files of the archive
"Deciding loneliness is NP-complete: papers, Lean 4 sources and exact checks" that formalise the complexity-theoretic layer of the
lonely runner decision problem. This repository contains the paper and its literature search record only; the Lean sources are in the archive (see below).
Nothing here bears on the truth of the Lonely Runner Conjecture.

## Abstract

For a finite set V of positive integers let ML(V) = max over real t of min over v in V of the distance from tv to the nearest integer. The decision problem Lonely asks, for speeds and a rational threshold delta given in binary, whether ML(V) >= delta. The paper describes the part of an archive of Lean 4 files that checks the complexity-theoretic layer of this problem in the proof assistant, with Mathlib as the only library. Polynomial-time maps are written in an explicit function algebra PT of 19 constructors. Every function of PT, presented as a term of a deep embedding, compiles to a stack machine over binary trees with polynomially many weighted steps, the five arithmetic instructions of that machine being replaced by bit programs with proved weight bounds. The stack machine is simulated by a machine of Mathlib's Turing.TM2 in at most 11W+1 steps for a run of weight W, so that every function of PT is TM2ComputableInPolyTime (the machine built has five stacks over a four-letter alphabet). NPtm is defined as the class of languages with a verifier of this kind and witnesses of polynomially bounded binary length. Then Lonely is NP-complete relative to NPtm, i.e. verifiers polynomial-time on Mathlib's multi-stack Turing machines with finite alphabets, for types with a polynomial-time serialisation (Lean theorem lonely_np_complete): membership and hardness are theorems of the kernel, the hardness reduction being the composition L -> TCSP (a Cook-Levin-style tableau of the verifier) -> EXACT-ONE -> SUBSET-SUM -> PARTITION -> Lonely. The same holds for every fixed rational delta in (0,1/2). The kernel-checked statements depend on no axiom beyond propext, Classical.choice and Quot.sound, for 88 modules and 5,215 theorem constants. Formalisations of Cook-Levin exist in other systems and in other Lean libraries; the chain here is relative to Mathlib's TM2ComputableInPolyTime and has not been compared with them. The paper states what is not claimed (among others: single-tape machines, independence of the encoding, strong hardness, the textbook equality of NPtm with NP), describes a weakness of a generic NP definition found by an independent AI reader, and its repair. The proofs, code and text were produced by Anthropic's Claude models under the direction of the author; no human expert has read this material.

## The qualifier for NP-completeness

Every statement of NP-completeness in the paper and here is **relative to NPtm on Mathlib's multi-stack Turing machines with finite alphabets, for types with a polynomial-time serialisation (SerPT)**. The paper does not claim single-tape machines, independence of the encoding, strong hardness, or the textbook equality of NPtm with NP.

## Structure

- `paper/paper.tex`, `paper/paper.pdf` : the paper (16 pages; recompiled with latexmk until stable, no warnings, no overfull boxes, no undefined references).
- `paper/search_record_2026-12-24.md` : record of the literature search of 2026-12-24 (web pages and abstracts only; no code or PDFs read). The paper refers to it.
- `CHANGES.txt`, `SHA256SUMS`, `CITATION.cff`, `.zenodo.json`, `LICENSE.md`.

## Relation to the archive (DOI chain)

The Lean sources, the long papers (Paper A and Paper B), `RESULTS.md`, `PROVENANCE.md` and the exact checks are in the archive repository
https://github.com/ElVec1o/lonely-runner-np-complete :

- concept DOI (all versions): 10.5281/zenodo.25525017;
- version 1.4.2 (2026-12-24, documentation only; adds a related-work note on Cook-Levin formalisations, "and later versions" wording and a pointer to this paper): 10.5281/zenodo.25599637. **The paper cites this version (the latest at the time of writing).**
- version 1.4.1 (2026-12-24, documentation only; `lean/` and `scripts/` byte-identical to 1.4.0; records a clean-copy build): 10.5281/zenodo.25597100.
- version 1.4.0 (2026-12-23): 10.5281/zenodo.25582620. **This is the version audited for the paper**: its counts (89 Lean files, 35,621 lines, 88 modules, 5,215 theorem constants, audit run of 2026-12-23 UTC) are those of 1.4.0, which version 1.4.1 leaves unchanged.

The paper states what the clean-copy build of archive tag v1.4.0 (2026-12-24) does and does not cover: run by the author with the commands of the shipped script, one module per process, Mathlib prebuilt and not rebuilt, the toolchain trusted, the lake route not exercised, not independent; the audit then reported 88 modules and 5,215 theorem constants, standard axioms only (record: `clean_build/README.md` of archive version 1.4.1 and later).

## AI assistance

The proofs, code, checks and text were produced with Anthropic's Claude models under the direction of the author, Vico Bonfioli, who takes responsibility for the
content. No AI system is an author. No human expert has read the paper or the Lean files.

## Limitations

The paper is not peer reviewed and no human referee has read it. The NP-completeness is relative to the definition NPtm on Mathlib's Turing machines and not claimed equal to NP in the textbook sense; the generic class InNP of the archive is not claimed to mean NP. The Lean files are not in this repository; checking them requires the archive. The paper compares itself with other formalisations of Cook-Levin only through the web pages and abstracts listed in the search record; nothing is claimed about their relation to this chain. The hardness results are hardness in the weak sense (speeds in binary).
