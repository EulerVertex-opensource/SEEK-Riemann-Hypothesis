---
type: definition
title: "The μ-edge predicate for grid nodes"
status: draft
depends_on: [grh_data_node]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsMuEdge"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "30-30"
  statement_hash: "19bd3c3a7ce4"
  proof_hash: "f5c9d560831f"
---

## Statement

A node is a triple $`(z,a,b)\in\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. It represents $`V_{a,b}`$ when $`z=\mathrm{false}`$ and $`Z_{b,a}`$ when $`z=\mathrm{true}`$. For any two nodes $`p=(z,a,b)`$ and $`q=(w,c,d)`$, we say that $`(p,q)`$ is a $`\mu`$-edge if

```math
(p,q)\text{ is a }\mu\text{-edge}\quad\Longleftrightarrow\quad (z=\mathrm{true}\ \Longleftrightarrow\ a\ne c).
```

Thus the first natural-number coordinate changes if the source lies in the $`Z`$ grid and stays the same if the source lies in the $`V`$ grid. The target grid tag $`w`$ and the second natural-number coordinates $`b`$ and $`d`$ are unrestricted.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L30-L30)

```lean
/-- The μ-edges from p to q (those whose character `Data.edgeChar` carries the twist): the first
index changes if p lies in the grid Z, and stays if p lies in the grid V. -/
abbrev IsMuEdge (p q : Node) := p.1 ↔ p.2.1 ≠ q.2.1
```
