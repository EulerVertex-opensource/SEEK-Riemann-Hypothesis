---
type: definition
title: "Embedding the basis indices of $X_0$ into the full basis index set"
status: draft
depends_on: [grh_bessel_index, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.indexX₀"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "57-57"
  statement_hash: "e1a5757b87b3"
  proof_hash: "c6689211112a"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with a natural number $`\varrho`$ counting the hyperbolic planes, a finite set $`\kappa`$ indexing the basis of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Write $`\mathrm{Fin}\,\varrho=\{i\in\mathbb N:i<\varrho\}`$, let $`\{*\}`$ be the singleton index set for $`z`$, and write $`\sqcup`$ for the tagged disjoint union, with $`\iota_1`$ and $`\iota_2`$ the inclusions of its left and right summands. The full basis index set is the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=\mathrm{Fin}\,\varrho\sqcup\bigl((\kappa\sqcup\{*\})\sqcup \mathrm{Fin}\,\varrho\bigr)`$. For each $`j\in\kappa`$, we write $`x_j`$ for the index in the whole basis of the basis vector $`x_j`$ of $`X_0`$:

```math
x_j=\iota_2\bigl(\iota_1(\iota_1(j))\bigr)\in I_{\mathrm{Bessel}}.
```

The innermost inclusion selects the $`X_0`$ indices within the middle summand. The next selects the middle summand within the outer right summand, and the outermost inclusion places the result in the full index set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L57-L57)

```lean
/-- The index, in the basis of the whole space, of the basis vector j of X₀. -/
abbrev Shape.indexX₀ (j : 𝔰.κ) : 𝔰.BesselIndex := .inr (.inl (.inl j))
```
