---
type: definition
title: "Tower degree $\\mathrm{towerDeg}(s)=3^{\\lfloor\\log_3 s\\rfloor+5}\\cdot 2^{s}$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "towerDeg"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "41-41"
  statement_hash: "2b5a7291431d"
  proof_hash: "6c986c8daf70"
---

## Statement

The tower degree attached to a natural number $`s`$ is $`3^{\lfloor \log_3 s\rfloor+5}\cdot 2^{s}`$, and we write it as $`3^{\lfloor\log_3s\rfloor+5}2^s`$.

**Conventions.** The only argument is $`s\in\mathbb N`$, and the numerals and the product are in $`\mathbb N`$.

```math
\mathbb N\to\mathbb N,\qquad s\longmapsto 3^{\lfloor\log_3 s\rfloor+5}\cdot 2^{s}.
```

Here $`\lfloor\log_3 s\rfloor=\max\{k\in\mathbb N: 3^k\le s\}`$ for $`s\ge1`$, and it is read as $`0`$ for $`s=0`$. So the tower degree at $`s=0`$ is $`3^5=243`$.

The definition also records that the tower degree is nonzero. This holds because $`3^{a}\cdot 2^{s}\neq 0`$ for all $`a,s`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L41-L41)

```lean
def _root_.towerDeg := 3 ^ (.log 3 s + 5) * 2 ^ s deriving NeZero
```
