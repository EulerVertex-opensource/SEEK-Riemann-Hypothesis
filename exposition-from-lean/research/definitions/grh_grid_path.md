---
type: definition
title: "Directed edge set of a grid path"
status: draft
depends_on: [grh_row_edge, grh_leg_edges]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridPath"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "95-95"
  statement_hash: "169f6fa6ccbf"
  proof_hash: "5819b006d8df"
---

## Statement

Let $`P`$ be a parameter record and $`D'\in\mathrm{Data}(P)`$ an admissible data record. Write $`m\in\mathbb N`$ for the number of theta lifts of $`D'`$. For a Boolean grid label $`z`$ and natural numbers $`a,b`$, we write $`\mathsf E_{z,a,b}`$ for the edge set of the grid path, the following finite set of ordered pairs of nodes in $`\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$:

```math
\mathsf E_{z,a,b}
= \bigl\{((z,i,b),(z,i+1,b))\mid i\in\mathbb N,\ i< a\bigr\}
\cup \bigl\{((z,0,j),(z,0,j+1))\mid j\in\mathbb N,\ b\le j< m\bigr\}.
```

The pairs in the first set are the [row edges](grh_row_edge.md) at $`(z,i,b)`$. In each ordered pair, the first node is the source and the second is the target. The first set is empty when $`a=0`$, and the second is empty when $`b\ge m`$. Both $`a`$ and $`b`$ range over all natural numbers.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L95-L95)

```lean
/-- The edges of a path in grid z: (0, j) → (0, j+1) for b ≤ j < m, and (i, b) → (i+1, b) for i
< a. -/
def gridPath (z : Bool) (a b : ℕ) := (range a).image (rowEdge z · b) ∪ D'.legEdges z b
```
