---
type: definition
title: "Loss exponent of a divided splitting"
status: draft
depends_on: [grh_divided_splitting]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "DividedSplitting.loss"
  module: "New.Rows.CartanIntegrality"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/CartanIntegrality.lean"
  lines: "19-20"
uses_definitions: []
---

## Statement

Let $`V`$ be a [divided splitting](grh_divided_splitting.md) of an auxiliary pair $`O`$ with blocks $`N,m`$, finite divided index set $`a`$ and divided embedding $`d_V:a\hookrightarrow N`$, and let $`k^\pm_O`$ be the column counts of $`O`$. The loss exponent of $`V`$ is the natural number
```math
\ell(V)=\sum_{\tau\in V_E^\infty}\Bigl(|d_V(a)|\sum_{0\le h<|N|}k^+_O(\tau,h)+|m|\sum_{0\le h<|m|}k^-_O(\tau,h)\Bigr),
```
where $`|d_V(a)|=|a|`$ is the size of the image of the divided embedding.

## Formalization

```lean
noncomputable def loss := ∑ τ, (#(univ.map V.dividedEmb) * (range (card N)).sum (O.colsPlus τ) +
  card m * (range (card m)).sum (O.colsMinus τ ·))
```
