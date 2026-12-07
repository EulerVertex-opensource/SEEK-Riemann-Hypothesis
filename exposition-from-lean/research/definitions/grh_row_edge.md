---
type: definition
title: "The row edge of a grid node"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.rowEdge"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "88-88"
  statement_hash: "bffa8d5f9d9a"
  proof_hash: "0f048036e677"
---

## Statement

For a Boolean $`z\in\{\mathrm{false},\mathrm{true}\}`$ and natural numbers $`a,b\in\mathbb N=\{0,1,2,\ldots\}`$, the row edge at $`(z,a,b)`$ is the ordered pair
```math
((z,a,b),(z,a+1,b)).
```
Each endpoint belongs to $`\{\mathrm{false},\mathrm{true}\}\times(\mathbb N\times\mathbb N)`$, and the node $`(z,(a,b))`$ is written $`(z,a,b)`$. The first endpoint is the source and the second is the target. The edge increases the row index $`a`$ by one and keeps the Boolean coordinate $`z`$ and the other natural-number index $`b`$ fixed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L88-L88)

```lean
/-- The ordered pair of grid nodes (`Data.Node`) from (z, a, b) to (z, a + 1, b): the edge
that raises the index a by one. -/
abbrev rowEdge (z : Bool) (a b : ℕ) := ((z, a, b), z, a + 1, b)
```
