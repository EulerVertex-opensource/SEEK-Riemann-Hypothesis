---
type: definition
title: "The natural-number parameter N₁"
status: draft
depends_on: [grh_tower_deg, grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Parameters.N₁"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "44-44"
  statement_hash: "59259dfe0de7"
  proof_hash: "c141036131b3"
uses_definitions: []
---

## Statement

For each [parameter record](grh_parameters_2.md) $`P=(N_0,d)`$ with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$, and each $`s\in\mathbb N`$, we write $`N_1=N_1(P,s)`$ for the natural number
```math
N_1(P,s):=N_0\cdot 3^{\lfloor\log_3 s\rfloor+5}\,2^s\in\mathbb N,
```
the product of $`N_0`$ and the [tower degree](grh_tower_deg.md) of $`s`$. Here $`\lfloor\log_3 s\rfloor`$ is the floor of the base-$`3`$ logarithm for $`s\ge1`$, and it is read as $`0`$ for $`s=0`$; thus $`N_1(P,0)=243N_0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L44-L44)

```lean
abbrev N₁ := P.N₀ * towerDeg s
```
