# GRH Proof Atlas

A natural-language proof, translated from
[grh-lean](https://github.com/lsernau/grh-lean), a machine-checked Lean 4 proof
of the Riemann Hypothesis and of the Generalized Riemann Hypothesis for
Dirichlet L-functions. Everything here is based on the **compact edition**
(`grh-compact`) at commit
[`72fead1`](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact).

> **Status: working draft.** The Lean proof has been machine-checked. Its
> authors state that no mathematician has yet read it through. The text here
> was written by AI models from the Lean source and checked by separate,
> independent AI sessions; the printed results of the paper were then
> rechecked one by one and repaired.
> **No mathematician has read this text either.**
> Treat it as a reading aid, not as a refereed paper.

## Start here

- **30-minute overview:** [`main_guide.pdf`](main_guide.pdf) — 53 pages (introduction, 12-page proof overview, worked walkthrough, core notation guide, and references).
- **Full paper:** [`main.pdf`](main.pdf) — 1,358 pages (Part I Chapters 1–8 + Appendix A). Keep both PDFs in the same folder so cross-PDF links work.
- **Interactive map:** [`proof-atlas.html`](proof-atlas.html) — offline browser map of all 4,831 nodes, five guided tours, and routes to the main theorems.

![GRH Proof Atlas — The proof at a glance](assets/proof-atlas-preview.png)

*Preview of `proof-atlas.html`: all 4,831 nodes and 45,288 dependencies grouped by Lean folder around the five main theorems, with five interactive guided tours.*

## Proof architecture

Part I proves the main theorems by comparing an **upper bound** and a **lower bound** for the covolume of one family of lifted automorphic forms, yielding a one-sided bound on a weighted prime sum that feeds an analytic nonvanishing criterion:

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/proof-architecture-dark.png">
  <img src="assets/proof-architecture-light.png" width="880" alt="Proof architecture: Chapters 8, 4 and 3 give the upper bound (short independent rows, Corollary 1.9); Chapters 6, 7 and 5 give the lower bound (long integral rows, Lemma 1.10 = Theorem 5.36); with Chapter 2 (admissible data, Theorem 2.20) they feed Chapter 1 (covolume comparison and the analytic criterion), which proves the five main theorems.">
</picture>
</p>

## The five main theorems

| Theorem | Statement summary | Paper (Part I) | Knowledge-base node |
| --- | --- | --- | --- |
| **Nonvanishing for Re(s) > 1/2** | For every Dirichlet character χ mod N and Re(s) > 1/2, L(χ, s) ≠ 0 (unless χ is trivial and s = 1). | Theorem 2 | [`grh_l_function_ne_zero_of_half_lt_re`](research/assets/grh_l_function_ne_zero_of_half_lt_re.md) |
| **Dirichlet GRH (all characters)** | Every zero of L(χ, s) in the critical strip 0 < Re(s) < 1 has Re(s) = 1/2. | Corollary 3 | [`grh_l_function_eq_zero_re`](research/assets/grh_l_function_eq_zero_re.md) |
| **Dirichlet GRH (primitive characters)** | Same statement specialized to primitive Dirichlet characters χ. | Corollary 3 | [`grh_l_function_eq_zero_re_of_is_primitive`](research/assets/grh_l_function_eq_zero_re_of_is_primitive.md) |
| **Riemann Hypothesis (Mathlib form)** | Mathlib's `RiemannHypothesis`: every nontrivial zero of ζ(s) lies on Re(s) = 1/2. | Theorem 1 | [`grh_riemann_hypothesis`](research/assets/grh_riemann_hypothesis.md) |
| **Riemann Hypothesis (explicit form)** | If ζ(s) = 0, s ≠ 1, and s ∉ {−2, −4, −6, …}, then Re(s) = 1/2. | Theorem 1 | [`grh_riemann_zeta_eq_zero_re`](research/assets/grh_riemann_zeta_eq_zero_re.md) |

## Reading routes by background

| Reader background | Recommended entry points | May defer on a first pass |
| --- | --- | --- |
| **Analytic number theory** | Overview, Chapter 1 (§1.1, §1.5–1.7), Chapter 2 (Thm. 2.20), and the Appendix A analytic bridge. | Chapters 3–8 (treat as black boxes via Table 1). |
| **Automorphic forms & theta lifts** | Overview, Core notation guide, Chapter 3 (§3.2–3.6), Chapter 5 (§5.2–5.6), Chapter 6 (§6.2–6.7). | Restated definitions in §3.1, §5.1, §6.1. |
| **Representation theory & harmonic analysis** | Overview, Chapter 4 (§4.1–4.6), Chapter 8 (discrete series), Chapter 7 (§7.3–7.7, Selmer bounds). | Restated definitions in §7.1–7.2; analytic endgame in Chapter 1. |
| **Single-chapter refereeing** | Target chapter's opening guide box and end-of-chapter dependency diagram, then follow links into Appendix A and the `Lean:` footers. | Unrelated chapters; deeper dependencies are in `research/` and `proof-atlas.html`. |

## What is here

| Path | What it is |
| --- | --- |
| [`main.pdf`](main.pdf) | The paper, 1,358 pages, built from the LaTeX source below. It opens with the statements of the main theorems and an introduction that outlines the proof, names its key results (Theorems A, B and C and the main inequality), and has a diagram of how the chapters depend on one another and a table of where each input of the main theorems is proved. Each chapter of Part I opens with a guide box and ends with a figure of its dependencies; Section 8.6 collects how the proof of the main theorems is completed. Part II opens with a reader's companion: a 12-page overview of the proof with a dictionary of terms, a worked walkthrough that tracks the scales through the proof, and a core notation guide that also records each chapter's local notation. Appendix A opens with a subject table, and each item says where it is used. Each Part I statement ends with a small line linking the Lean declarations it translates. |
| [`main_guide.pdf`](main_guide.pdf) | A 53-page reader's guide for a first reading: the introduction with the statements of the main theorems, the overview of the proof, the worked walkthrough, the core notation guide and the references of the paper, printed on their own. Its references to the chapters and appendices of the paper link into the full PDF, so keep the two files in the same folder. |
| [`proof-atlas.html`](proof-atlas.html) | An interactive map of the 4,831 nodes: five guided tours through the main line of the proof, routes from cited results up to a main theorem, the outline of Part I, the Lean folders, and a page for every node with its statement, its Lean statement and where it appears in the paper. Download the file and open it in a browser; it works offline. Its buttons that open a page of the PDF or a node file use paths relative to this folder, so they work when the file stays in a downloaded copy of the repository next to the PDF and `research/`. |
| [`main.tex`](main.tex), [`guide.tex`](guide.tex), [`grh_preamble.tex`](grh_preamble.tex), [`sections/`](sections/), `macros.tex`, `notations.tex`, `references.bib` | Their LaTeX source (`lualatex main.tex`, three runs; then `lualatex guide.tex`, two runs, which reads the paper's `main.aux` for its references; see the comment at the top of `guide.tex` for the file names). |
| [`research/assets/`](research/assets/) | 2,857 results (theorems, lemmas, propositions), one node per file, each with its statement, proof and dependencies. 261 of them, with 110 of the definitions, translate short Lean lemmas and auxiliary definitions that the paper names in its dependency lists (tag `kb-fill`); every such name in the PDF links to its node. |
| [`research/definitions/`](research/definitions/) | 1,792 definitions, one node per file. |
| [`research/library/`](research/library/) | 345 nodes from the literature (281 results, 64 definitions), in 109 collections, one per source. The main theorems depend on 305 of them, from 97 sources; the other 40 are not in that closure. |
| [`research/project.md`](research/project.md) | The five main theorems the project establishes. |
| [`research/papers/`](research/papers/), [`research/papers.md`](research/papers.md) | The cited sources and where each one is used. |

**What is printed and what is not.** The paper is layered in three levels:

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/paper-layers-dark.png">
  <img src="assets/paper-layers-light.png" width="880" alt="Printed in the paper: Part I (Chapters 1-8) cites Appendix A (747 items). Not printed: Appendix A rests on the knowledge base, the 4,831-node closure in research/ and proof-atlas.html.">
</picture>
</p>

1. Part I gives the whole argument (Chapters 1–8).
2. Appendix A prints every result and definition that Part I cites, with its proof. Part I and Appendix A together hold about 830 printed nodes. The proofs of fourteen Part I statements are given at the end of Appendix A (items A.734–A.747) rather than in their chapters; Section 8.6 of the paper lists them. The zeta identities of Lemma 1.20 are taken from Mathlib, and the lemma links to the Mathlib declarations.
3. The remaining nodes of the closure are not printed: the 305 cited results from the literature, and the deeper lemmas and definitions behind Appendix A. They are in [`research/`](research/) and can be browsed in [`proof-atlas.html`](proof-atlas.html). Appendix B lists the deeper Lean declarations.

The Lean development remains the authoritative proof.

The five main theorems depend, transitively, on 4,831 of these nodes, with
45,288 dependencies between them.

**Reading nodes on GitHub.** GitHub renders at most about 1,300 formulas on one page, so the later formulas of eight very long nodes show as "Unable to render expression" there: [`grh_spherical_compat_of_split`](research/assets/grh_spherical_compat_of_split.md), [`grh_height_le_inv_ratio`](research/assets/grh_height_le_inv_ratio.md), [`grh_unfold_stage_even`](research/assets/grh_unfold_stage_even.md), [`grh_has_type_mark_operator`](research/assets/grh_has_type_mark_operator.md), [`grh_table_theta_adjoint_eq_zero`](research/assets/grh_table_theta_adjoint_eq_zero.md), [`grh_ramified_columns_fill_rows`](research/assets/grh_ramified_columns_fill_rows.md), [`grh_ribet_columns`](research/assets/grh_ribet_columns.md) and [`grh_gap_exists_tie`](research/assets/grh_gap_exists_tie.md). Read them in VS Code with the SEEK-MATH extension or in any Markdown viewer with KaTeX (the files themselves are complete).

The folder is a SEEK-MATH project: open it in VS Code with the SEEK-MATH
extension to browse the nodes and their dependencies in its dashboard. The
[SEEK](https://github.com/EulerVertex-opensource/SEEK) repository explains how
to install it (an agent can do it from one message) and documents it in
detail.

The files under `research/` use GitHub's math forms (`` $`...`$ `` and `math`
blocks), so that GitHub's preview shows their formulas; the LaTeX source of the
paper keeps the usual forms.

## How it was made and checked

1. **Translate.** Starting from the five main theorems, the Lean proof was
   split into 6,600 declarations with their dependencies. Each was translated
   into natural-language mathematics and checked against the Lean source by a
   separate AI session that saw only the draft and the source; a text that
   failed the check was rewritten.
2. **Complete.** The nodes the main theorems need were moved into SEEK-MATH.
   Lean names became mathematical notation, standard results became citations
   to the literature, and SEEK-MATH wrote proofs for the steps that had none,
   each checked by an independent referee session.
3. **Check the text alone.** Every node except the cited results was then read
   against the statements of the results it uses, with the Lean source set
   aside. The gaps found were repaired from the Lean source and checked again.
4. **Check the citations.** The results taken from the literature were checked
   against their sources, where a copy was available, by two independent AI
   checks (Claude and Codex). The sources are listed in
   [`research/papers.md`](research/papers.md).
5. **Write and recheck.** The paper was written from the nodes. Every printed
   result of Part I and Appendix A was then rechecked independently, and the
   gaps found were repaired, first in the paper and then in the nodes.

The system itself is described in the [top-level README](../README.md#seek-math).

## How to report an issue

This draft is published so that mathematicians and readers can check it. If you spot a gap, misstatement, or mismatch with `grh-lean`, please open a GitHub issue with the **node ID** (for example `grh_...`) or the **PDF page / statement number** (for example `Lemma 3.13` or `A.458`).

## Credits and licence

The proof is by Levent Alpöge, with Claude
([remark](https://alpo.ge/remark.pdf)). The compact edition in
[lsernau/grh-lean](https://github.com/lsernau/grh-lean) was produced at
Anthropic with Claude. The grh-lean repository is licensed under Apache-2.0.
Descriptions and Lean statements quoted in this repository come from its
source files.
This folder is licensed under CC BY-NC-SA 4.0, except the quoted Lean code,
which stays under the Apache License 2.0; see [`LICENSE`](../LICENSE).
