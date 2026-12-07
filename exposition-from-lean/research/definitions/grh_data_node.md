---
type: definition
title: "Nodes of the two grids"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.Node"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "96-96"
  statement_hash: "c416f35aa46b"
  proof_hash: "a681fbdeb5ba"
---

## Statement

We write $`\mathcal N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$ for the set of nodes of the two grids, with $`\mathbb N=\{0,1,2,\ldots\}`$; a node is a triple $`(z,a,b)\in\mathcal N`$. The Boolean coordinate $`z`$ selects the grid, and $`a`$ and $`b`$ are its natural-number indices. For fixed admissible parameters and data, the [framed Hermitian space](grh_grid_space.md) at offset zero is $`V_z(a,b)`$, denoted $`V_{a,b}`$ when $`z=\mathrm{false}`$ and $`Z_{b,a}`$ when $`z=\mathrm{true}`$, with the subscripts reversed in the latter case. Every such triple is a node.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L96-L96)

```lean
/-- Nodes of the two grids: triples (z, a, b), standing for the space V_{a,b} if z is false and
Z_{b,a} if z is true. -/
abbrev Node := Bool × ℕ × ℕ
```
