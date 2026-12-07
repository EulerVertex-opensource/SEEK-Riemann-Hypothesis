# Exposition reviews

Three expositions by other people of the Alpöge–Claude proof of the Riemann
Hypothesis, transcribed into SEEK-MATH research nodes, checked node by node by
SEEK-MATH, and summarised in one report, [`report.html`](report.html).

This is the companion of [`../exposition-from-lean/`](../exposition-from-lean/),
where we translated the Lean proof ourselves. Here the source is an exposition
someone else wrote. Every result, proof, definition and convention is
transcribed **verbatim**, then each node is checked as written. Nothing in
these texts was corrected or completed.

> **Status: AI-checked, not refereed.** Every verdict comes from SEEK-MATH,
> which checked each node of each text with AI; no mathematician has reviewed
> the checks. "Not complete" means not complete as verified by these checks,
> not that the argument is wrong.

## The three texts

| # | Title | Author line | Date |
| --- | --- | --- | --- |
| 01 | *The Alpöge–Claude Argument for the Riemann Hypothesis* | Jimmie Adriazola | 2026-11-26 · 117 pp. |
| 02 | *The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function* | Claude Fable 5.2, Codex Astra 6.2 and Gemini Carbon, at the behest of Michael O. Rubinstein | Version 2 · 2026-11-22 |
| 03 | *A Proof of the Generalized Riemann Hypothesis for Dirichlet L-Functions* | Credited to Levent Alpöge and Claude; exposition by Kaiwen Jin from grh-compact | 2026-11-30 · 337 pp. |

The texts differ in scope: 01 covers the Riemann hypothesis, 02 the Riemann
zeta function, 03 Dirichlet L-functions.

Each source is pinned to the exact file that was read. All hashes are SHA-256.

### 01-adriazola-rh

- Repository: <https://github.com/jimjamzola/RH-Alpoge-Reconstruction>, commit
  [`1cc63e9`](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/1cc63e998d2fbed1a835f7ecdc5cb8258d588523/canonical)
  (2026-11-26), folder `canonical/`, entry `canonical/main.tex`. The
  repository's other versions (`manuscript/`, `JustRH/`) were not used.
- File read: `canonical/main.pdf` at that commit, hash
  `c0f7134dd26ab5a74cedb43ecc16bce8c65b6907b1af881c5cf5ece1e2d5a405`.
- Re-checked 2026-11-30: `canonical/` is unchanged up to HEAD `7bb26c7`.

### 02-rubinstein-rh-zeta-v2

- URL: <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper_v2.tex>,
  listed on <https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/>. The
  file is on a personal web page, not in a git repository, so the hash is the
  only pin. Server `Last-Modified`: 2026-11-23 05:10:19 GMT.
- File read: the TeX file, downloaded 2026-11-29, hash
  `e0f49211daeb4156c80f912469c601091f7863418c7b93bea237bae90a9c0500`. The
  local PDF was compiled from it (264 pages) and is not the PDF on the web
  page.
- Re-checked 2026-11-30: the file on the server has the same hash.

### 03-jin-grh-dirichlet

- Repository: <https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis>,
  commit
  [`6aef966`](https://github.com/yuiyuiui/Natural-Language-Proof-Generalized-Riemann-Hypothesis/tree/6aef966fdad559c5bc53141cf3820cbfb8985e44)
  (2026-11-30, "Publish the revised 337-page Dirichlet GRH manuscript"),
  `main.tex` and its 28 `sections/*.tex`.
- File read: `main.tex` with every `\input` inlined between
  `% ===== begin/end <path>` markers, hash
  `75200f63f858f0dd3e77036302fbd2bdb2dc51888fb5e548f69764431dc9d383`.

For 01 and 02 the same provenance is in each project's `research/papers.md` and
`research/papers/<slug>/metadata.yaml`. The source files themselves are not in
this repository. For 02
the transcription of the source used for extraction is not included either;
read the source at the link above.

## How SEEK-MATH checked them

Each text got its own SEEK-MATH project, worked on by an agent in a SEEK-MATH
session opened on that project.

1. **Extract.** The agent transcribed every result (with its proof),
   definition, assumption and convention verbatim into research nodes, and
   recorded what each one uses (`depends_on`, `uses_definitions`). The text
   was declared the researcher's own manuscript (`source.kind: original`), so
   that SEEK-MATH checks it as written instead of repairing it. The research
   loop, which would try to fill gaps, was never started.
2. **Check each node.** The SEEK-MATH command `research-loop check` checked
   every node on its own: did its proof pass, or is there a gap? The report
   gives every verdict.
3. **Check the extraction.** The SEEK-MATH command `check coverage` compared
   the nodes with the source and reported missing dependency links and content.

A node's own check says nothing about what it rests on. Completeness does: the
**closure** of a node is everything it depends on, transitively.

- **Complete**: SEEK-MATH confirmed its proof, and every node in its closure.
- **Passed, blocked upstream**: its proof was confirmed, but something in its
  closure was not.
- **Break point**: SEEK-MATH found a gap in it, and its whole closure passed.
  This is where a chain first breaks; fixing these unblocks the most.
- **Gap**: SEEK-MATH found a gap in it, and something upstream failed too.
- **No proof** and **Conjecture**: nothing to check; never counted as passed.

**Caveat.** `check coverage` found dependency links that the extraction did
not record, in all three texts. Completeness is computed over recorded links
only, so some closures are too small, and some nodes marked complete or break
point may in fact rest on a failing node. The report lists these findings.

## The report

[`report.html`](report.html) is one self-contained file. Open it in a browser;
it works offline, in light or dark mode.

**How it is made.** An agent computed every node's status from the research
files and the SEEK-MATH command `check summary`, and wrote the report.

**What is in it.** An overview, then one page per text with the same layout.

- **Overview** (the core of the report):
  - a card per text: the verdict, main results complete, and the status mix;
  - a comparison table of every count below;
  - *where each chain breaks*: the five break points per text that block the
    most nodes;
  - the statuses, colours and legends, and the method and sources.
- **Each text's page:** the verdict and its main results; statistics and a
  graph by section; a dependency graph of every node; a searchable table of
  every node with SEEK-MATH's gap note; the sources and method.

### Results

| | 01 | 02 | 03 |
| --- | ---: | ---: | ---: |
| Nodes | 220 | 272 | 189 |
| Results · definitions | 173 · 47 | 183 · 89 | 136 · 53 |
| **Main results complete** | **0 of 3** | **12 of 45** | **0 of 8** |
| Own check passed | 94 | 180 | 65 |
| Own check found a gap | 124 | 73 | 124 |
| No proof · conjecture | 1 · 1 | 4 · 15 | 0 · 0 |
| Complete | 28 | 92 | 22 |
| Passed, blocked upstream | 66 | 88 | 43 |
| Break points | 12 | 36 | 11 |
| Gap (status) | 112 | 37 | 113 |
| `check coverage` findings | 6 | 4 | 7 |
| Checks run (UTC) | 2026-11-29 | 2026-11-29 | 2026-11-30 |

The break point that blocks the most nodes, per text:

- 01: the definition of an admissible datum (`admissible_datum`, §8), blocking
  171 nodes;
- 02: the parameters of Hypothesis O23 (`hypothesis_o23_parameters`, §III.10),
  blocking 50 nodes;
- 03: the definition of ranks, level primes, target space and projector
  (`def_automorphic_data`, §2), blocking 154 nodes.

Direct links: [01](report.html#p01), [02](report.html#p02),
[03](report.html#p03).

## Layout

```text
exposition-reviews/
├── README.md
├── report.html                   the report
├── 01-adriazola-rh/              one SEEK-MATH project per text
├── 02-rubinstein-rh-zeta-v2/
└── 03-jin-grh-dirichlet/
```

Projects are named `NN-<author surname>-<subject>`, numbered in the order they
were checked; the same `NN-name` names the report page. Inside
each project:

```text
.research-assistant.json   SEEK-MATH configuration
research/
  papers.md, papers/       source record (01, 02) and transcription (01 only)
  assets/                  results, one node per file
  definitions/             definitions, one node per file
main.tex, macros.tex, …    empty LaTeX skeleton from the template
```

## Formulas on GitHub

GitHub's preview of the node files cannot show some formulas: its math
renderer rejects commands such as `\operatorname` and the macros the source
texts define, and prints the formula as raw TeX instead. The node files keep
the notation of the extraction, because every check was made on the exact
text of its node. To read the nodes with all formulas, open a project
with SEEK-MATH; the source texts themselves are at the links above.
