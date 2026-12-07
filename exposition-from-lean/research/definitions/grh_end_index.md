---
type: definition
title: "Index type of the terminal grid node"
status: draft
depends_on: [grh_grid_index, grh_bessel_index, grh_data_shape]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.EndIndex"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "156-156"
  statement_hash: "499f42c87fe8"
  proof_hash: "5aa6207ce9d1"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Let $`m`$ be the number of theta lifts of $`D`$, let $`r`$ be the natural number $`r`$ of $`D`$, and put $`t=5r`$. For each Boolean $`z`$ and each $`a\in\mathbb N`$, we write $`I_z(a,m)`$ for the index set of the terminal node $`(a,m)`$ in grid $`z`$; it is the [index set](grh_grid_index.md) $`I_z(a,m)`$ of the grid node $`(z,a,m)`$. Let $`R=I_{\mathrm{Bessel}}`$ be the [Bessel basis index set](grh_bessel_index.md) of the [shape](grh_data_shape.md) of $`D`$, the row index set of $`D`$. Let $`\varepsilon=0`$ when $`z`$ is false and $`\varepsilon=1`$ when $`z`$ is true. Then the full defining formula is

```math
I_z(a,m)=B\!\left(B\!\left(B(R,\{\ast\},\varepsilon),\mathrm{Fin}(t+\varepsilon),a\right),\mathrm{Fin}(\max\{t-\varepsilon,0\}),m\right).
```

Here $`\{\ast\}`$ is the singleton type, $`\mathrm{Fin}(n)=\{k\in\mathbb N:k< n\}`$, and $`B(S,T,n)`$ is the iterated disjoint sum defined by $`B(S,T,0)=S`$ and $`B(S,T,n+1)=B(S,T,n)\sqcup T`$. The maximum expresses truncated subtraction in $`\mathbb N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L156-L156)

```lean
/-- The index set of the node (j, m) of grid z; these nodes carry the chain of lifts between
definite groups. -/
abbrev EndIndex := D.GridIndex z a D.m
```
