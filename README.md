# SEEK-Riemann-Hypothesis

Work on a proof of the Riemann Hypothesis by Levent Alpöge, with Claude, in
the version of its Lean development grh-lean, done with SEEK-MATH. Every folder that holds a `.research-assistant.json` file is a
SEEK-MATH project of its own.

## Start here

- **30-minute overview:** [`main_guide.pdf`](exposition-from-lean/main_guide.pdf) — 53-page standalone reader's guide (introduction, proof overview, worked walkthrough, core notation guide, and references).
- **Full natural-language proof:** [`main.pdf`](exposition-from-lean/main.pdf) — 1,358-page working draft (Part I Chapters 1–8 + Appendix A); keep in the same folder as the reader's guide for cross-PDF links.
- **Interactive proof map:** [`proof-atlas.html`](exposition-from-lean/proof-atlas.html) — offline browser map of all 4,831 nodes, five guided tours, and routes to the main theorems (details in [`exposition-from-lean/README.md`](exposition-from-lean/README.md)).
- **Reviews of other expositions:** [`exposition-reviews/report.html`](exposition-reviews/report.html) — offline node-by-node audit of three public expositions (details in [`exposition-reviews/README.md`](exposition-reviews/README.md)).

![GRH Proof Atlas — The proof at a glance](exposition-from-lean/assets/proof-atlas-preview.png)

*Preview of [`proof-atlas.html`](exposition-from-lean/proof-atlas.html): all 4,831 nodes and 45,288 dependencies grouped by Lean folder around the five main theorems, with five interactive guided tours.*

## Acknowledgements

The original proof is by Levent Alpöge, with Claude
([remark](https://alpo.ge/remark.pdf)). The compact Lean proof we translate,
[grh-lean](https://github.com/lsernau/grh-lean), was produced at Anthropic
with Claude; it is built on [Lean](https://lean-lang.org/) and
[Mathlib](https://github.com/leanprover-community/mathlib4). We thank everyone
who has made an exposition of the proof public, among them Jimmie Adriazola,
Michael O. Rubinstein and Kaiwen Jin, whose texts we review here.

We also pay tribute to every mathematician who has worked on the Riemann
Hypothesis since Riemann stated it in 1859, and to everyone who has given
their effort to this question. Today's work rests on what generations of them
built, one after another.

## Background

This repository follows a proof of the Riemann Hypothesis and of the
Generalized Riemann Hypothesis for Dirichlet L-functions by Levent Alpöge, with
Claude ([remark](https://alpo.ge/remark.pdf)). A machine-checked Lean 4
version was released on 2026-11-20 as a Lean library of about 17 million lines
of code ([joint statement by the Lean FRO and the Mathlib
Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)).
On 2026-11-25 a much shorter rewriting was published as
[grh-lean](https://github.com/lsernau/grh-lean); its compact edition,
`grh-compact`, has about 76,000 lines of code and states and proves the same
five main theorems. The version we follow is this compact edition. The authors of grh-lean state that no mathematician has yet read it
through.

A Lean proof of this size is hard to read as mathematics, and several
natural-language expositions of it, from about one hundred to over three
hundred pages, have appeared. This repository works towards a natural-language
proof that mathematicians can read and check, in two ways: we translate the
Lean proof ourselves, node by node, and we check, node by node, expositions
that other people have written.

## SEEK-MATH

SEEK-MATH is a system of AI agents for mathematical research, built by a team
from Stanford University, the University of California, Irvine, Arizona State
University and EulerVertex. Rather than asking a model to write a whole proof,
or letting agents talk freely, it leaves to the model only the steps that need
reasoning, and fixes the structure of the knowledge, the flow of work and the
checks by deterministic rules.

- **Knowledge in atomic nodes.** Results, definitions, ideas, proof plans,
  papers and known results are kinds of node with fixed meanings and explicit
  dependencies. Each result is one node, in one file.
- **Research in atomic steps.** Work is split into small steps (search for a
  counterexample, plan a proof, write the proof, check it). Rules fix each
  step's inputs, when it runs and what checks it triggers.
- **Minimal context.** Each step goes to its own agent, which receives only
  the material that step needs.
- **Independent checks.** Searches for counterexamples run in parallel. A
  written proof is checked by a separate agent that does not see the reasoning
  that produced it.
- **Correction by rule.** A failed check sends the proof back to be rewritten;
  a plan that fails is replaced by a new one.

Checked nodes are assembled into the paper. Which results count is always
decided by a person.

SEEK-MATH is open source in the
[SEEK](https://github.com/EulerVertex-opensource/SEEK) repository, as a VS Code
extension (working with Claude Code, Codex or Antigravity) and an Antigravity
App plugin, for LaTeX projects in Git or Overleaf. The repository documents it
in detail: the concepts behind it, getting started, the research loop, the
research file formats and collaboration. It is easy to try: send an agent

```text
Install SEEK-MATH from https://github.com/EulerVertex-opensource/SEEK, following its INSTALL.md.
```

and it installs SEEK-MATH and sets up a first example to run. To cite
SEEK-MATH, use the citation entry given there.

### How SEEK-MATH was used here

SEEK-MATH was built for original research. For this translation we relied
mainly on two of its parts: the node structure, which splits the proof into
results and definitions with recorded dependencies, and the independent checks.

## What is here

### Our translation of the Lean proof: [`exposition-from-lean/`](exposition-from-lean/)

We translated the Lean proof (the compact edition, `grh-compact`, of
[grh-lean](https://github.com/lsernau/grh-lean)) into natural-language
mathematics.

1. **Extract.** Starting from the five main theorems, the project's own Lean
   declarations were traced down to Mathlib (whose results are cited, not
   translated): 6,600 declarations, one node each, with 31,618 dependencies
   read automatically from the source.
2. **Translate and check.** Every node was translated, then checked against
   the Lean source by a separate, independent AI session, and sent back for
   rewriting when the check failed.
3. **Complete.** The nodes the five main theorems need were moved into
   SEEK-MATH and cleaned up: standard results were replaced by citations to
   the literature (checked against their sources by two independent AI
   checks, Claude and Codex), and SEEK-MATH filled the gaps that the
   translation left.
   Each node now records what its written proof uses, so there are more
   dependencies than in step 1: the five main theorems rest on 4,831 nodes,
   305 of them from the literature, with 45,288 dependencies.
4. **Write.** The paper was written from these nodes. The folder holds the
   paper, a short reader's guide to it, their LaTeX source, the nodes and an
   interactive map of them
   (`proof-atlas.html`, to download and open in a browser); see
   [`exposition-from-lean/README.md`](exposition-from-lean/README.md).
   The paper prints the argument (Part I) and every result and definition
   Part I cites, with its proof (Appendix A); the deeper nodes of the closure
   are not printed but are in `research/` and in the map.
5. **Recheck.** Every printed result of Part I and Appendix A was then
   rechecked by a separate session, and the gaps found were repaired, first in
   the paper and then in the nodes.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="exposition-from-lean/assets/proof-architecture-dark.png">
  <img src="exposition-from-lean/assets/proof-architecture-light.png" width="880" alt="Proof architecture: Chapters 8, 4 and 3 give the upper bound (short independent rows, Corollary 1.9); Chapters 6, 7 and 5 give the lower bound (long integral rows, Lemma 1.10 = Theorem 5.36); with Chapter 2 (admissible data, Theorem 2.20) they feed Chapter 1 (covolume comparison and the analytic criterion), which proves the five main theorems.">
</picture>
</p>

### SEEK-MATH reviews of other people's expositions: [`exposition-reviews/`](exposition-reviews/)

Three other people's expositions of the same proof, each transcribed verbatim
into SEEK-MATH research nodes and checked node by node, with nothing corrected
or completed. The report then shows, for every node, whether everything it
rests on passed too, and so which results are complete and where each chain of
reasoning first breaks.

The report is [`exposition-reviews/report.html`](exposition-reviews/report.html):
one offline file to open in a browser, with an overview of the three texts and
one page for each. How it was made is in
[`exposition-reviews/README.md`](exposition-reviews/README.md).


## Status and next steps

> **AI-written, AI-checked, not refereed.** The texts here were written by AI
> and checked by AI. No mathematician has yet read them in full. We publish
> them so that mathematicians and other readers can check them.

Next we plan to:

- **Strengthen correctness.** Recheck and revise the nodes that readers and
  mathematicians question.
- **Simplify the proof.** This version puts faithfulness to the Lean source
  first, without skipped steps, and so it is long. We will go back over the
  nodes, merge or restructure detail that only a machine proof needs, and aim
  for a shorter proof closer to how mathematicians write.

## Licence

Our texts, the paper, its LaTeX source, the research nodes, the proof map and
the review report are licensed under
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Quoted Lean code from grh-lean stays under the Apache License 2.0, and the
transcribed expositions in `exposition-reviews/` stay under their authors'
terms; [`LICENSE`](LICENSE) lists this material.
