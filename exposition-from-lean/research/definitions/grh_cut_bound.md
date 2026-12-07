---
type: definition
title: "Cut bound"
status: draft
depends_on: [grh_g_prod, grh_data_n, grh_data_f]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.cutBound"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "212-212"
  statement_hash: "92b0b5aee889"
  proof_hash: "a944be0b43c4"
---

## Statement

For any parameter $`P`$ and admissible datum $`D`$ for $`P`$, we write $`B_{\mathrm{cut}}`$ for the cut bound, the natural number
```math
B_{\mathrm{cut}}:=(g_0g_1)^{\,f\,n_m^2},
```
where $`g_0,g_1`$ are the [two primes of the data](grh_g_prod.md), $`f=\#V_E^\infty`$ is the number of infinite places of the associated number field $`E`$, $`m`$ is the number of theta lifts, and $`n_j=k+j(t+1)`$ for $`j\in\mathbb N`$ is the [rank at stage](grh_data_n.md) $`j`$; the products and powers in the displayed definition are natural-number operations.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L212-L212)

```lean
abbrev Data.cutBound := D.gProd ^ (D.f * D.n D.m ^ 2)
```
