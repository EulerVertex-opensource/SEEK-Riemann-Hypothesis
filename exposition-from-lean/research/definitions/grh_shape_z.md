---
type: definition
title: "Index of $z$ in the full basis"
status: draft
depends_on: [grh_bessel_index, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.z"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "60-60"
  statement_hash: "395b989ddb8f"
  proof_hash: "88694037624f"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Write $`\mathrm{Fin}\,\varrho=\{j\in\mathbb N:j<\varrho\}`$ and let $`\{\ast\}`$ be a one-point set. The full basis index set is the [Bessel index set](grh_bessel_index.md)
```math
I_{\mathrm{Bessel}}=\mathrm{Fin}\,\varrho\sqcup\bigl((\kappa\sqcup\{\ast\})\sqcup \mathrm{Fin}\,\varrho\bigr).
```
Writing $`\iota_1`$ and $`\iota_2`$ for the inclusions of the left and right summands of the corresponding disjoint union, we write $`z`$ for the index of the vector $`z`$ in the full basis:
```math
z=\iota_2\bigl(\iota_1(\iota_2(\ast))\bigr)\in I_{\mathrm{Bessel}}.
```
This selects the singleton index in the middle block $`\kappa\sqcup\{\ast\}`$. The index is defined also when $`\varrho=0`$ and both outer blocks are empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L60-L60)

```lean
/-- The index of z in the basis of the whole space. -/
abbrev Shape.z : 𝔰.BesselIndex := .inr (.inl (.inr ()))
```
