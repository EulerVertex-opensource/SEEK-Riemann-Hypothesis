---
type: definition
title: "Full-or-cut choice"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Side"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "80-80"
  statement_hash: "6a29a39b35d2"
  proof_hash: "6a29a39b35d2"
---

## Statement

A side is a choice between the labels “full” and “cut.” We write

```math
\{\mathrm{full},\mathrm{cut}\}
```

for the set of sides; it has exactly these two distinct elements. It depends on no parameters or hypotheses. The two names are labels only: this definition specifies no operation of cutting a function.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L80-L80)

```lean
class inductive Side | full | cut
```
