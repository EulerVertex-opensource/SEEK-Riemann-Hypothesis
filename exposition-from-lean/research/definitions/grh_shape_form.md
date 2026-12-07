---
type: definition
title: "Square Matrices on the Middle Basis of a Shape"
status: draft
depends_on: [grh_middle_index, grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.Form"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "66-66"
  statement_hash: "bd9ca5443ef2"
  proof_hash: "7f4f47f3f57a"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md), consisting of a natural number $`\varrho`$ counting hyperbolic planes, a finite index set $`\kappa`$ for the summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Its [middle basis index set](grh_middle_index.md) is $`I_{\mathrm{mid}}=\kappa\sqcup\{\ast\}`$, where the added index labels the vector $`z`$. For any set $`R`$, we write $`\mathrm{Mat}_{\kappa\sqcup\{*\}}(R)`$ for the set of all square matrices with rows and columns indexed by $`I_{\mathrm{mid}}`$ and entries in $`R`$. Equivalently, its elements are all functions $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}\to R`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L66-L66)

```lean
/-- The square matrices over R indexed by the basis of V_ϱ, serving as Gram matrices on V_ϱ. -/
abbrev Shape.Form R := Matrix 𝔰.MiddleIndex 𝔰.MiddleIndex R
```
