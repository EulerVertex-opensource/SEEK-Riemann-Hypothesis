---
type: definition
title: "Stage-$`n`$ path edges in both grids"
status: draft
depends_on: [grh_grid_path, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.path"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "99-99"
  statement_hash: "dbf5c2247c00"
  proof_hash: "3db833e76b14"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D'`$ be an [admissible datum](grh_data_2.md) for $`P`$, and let $`n\in\mathbb N`$. Write $`m`$ for the number of theta lifts of $`D'`$ and $`V=\{\mathrm{false},\mathrm{true}\}\times(\mathbb N\times\mathbb N)`$, writing $`(z,a,b)`$ for the node $`(z,(a,b))`$. We write $`\mathsf E_n`$ for the following finite subset of $`V\times V`$, with each edge ordered from its initial node to its terminal node.

```math
\mathsf E_n=
\bigcup_{z\in\{\mathrm{false},\mathrm{true}\}}
\left(
\{((z,i,n),(z,i+1,n)): i\in\mathbb N,\ i< n\}
\;\cup\;
\{((z,0,j),(z,0,j+1)): j\in\mathbb N,\ n\le j< m\}
\right).
```

Thus $`\mathsf E_n`$ is the union over both grid labels $`z`$ of the [directed edge sets of the grid paths](grh_grid_path.md) $`\mathsf E_{z,n,n}`$. For each grid label $`z`$, the horizontal edge set is empty when $`n=0`$, and the vertical edge set is empty when $`n\ge m`$. The union counts each ordered edge once.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L99-L99)

```lean
/-- The edges of the path of stage n: in both grids, those from (0, n) to (n, n) and those from (0,
n) to (0, m). -/
abbrev path := D'.gridPath false n n ∪ D'.gridPath true n n
```
