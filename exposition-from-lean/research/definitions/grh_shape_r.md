---
type: definition
title: "Rank of the whole space associated with a shape"
status: draft
depends_on: [grh_bessel_index, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.r"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "73-73"
  statement_hash: "dd95968bd4bf"
  proof_hash: "fd30b175fa17"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with a natural number $`\varrho`$ (the number of hyperbolic planes), a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Write $`\mathrm{Fin}\,\varrho=\{j\in\mathbb N:j<\varrho\}`$ and let $`\{\ast\}`$ denote the singleton index set for $`z`$. The middle basis index set is $`\kappa\sqcup\{\ast\}`$. We write $`r\in\mathbb N`$ for the rank of the whole space, the cardinality of the whole basis index set, the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, with distinct copies of $`\mathrm{Fin}\,\varrho`$ for the $`e_j`$ and $`e_j^*`$ indices:

```math
r=\left|I_{\mathrm{Bessel}}\right|=\left|\mathrm{Fin}\,\varrho\sqcup\bigl((\kappa\sqcup\{\ast\})\sqcup\mathrm{Fin}\,\varrho\bigr)\right|=2\varrho+|\kappa|+1.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L73-L73)

```lean
/-- The rank r of the whole space: the number of elements of the basis index set
`Shape.BesselIndex`. -/
abbrev Shape.r := Fintype.card 𝔰.BesselIndex
```
