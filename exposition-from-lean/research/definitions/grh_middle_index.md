---
type: definition
title: "Middle index type of a shape"
status: draft
depends_on: [grh_shape_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.MiddleIndex"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "47-47"
  statement_hash: "c1e9b30a4e5d"
  proof_hash: "72e463fb4fe4"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with a natural number $`\varrho`$ counting hyperbolic planes, a finite index set $`\kappa`$ for the basis of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. We write $`I_{\mathrm{mid}}`$ for the basis index set of $`V_{\varrho}=X_0\oplus\langle z\rangle`$, defined by

```math
I_{\mathrm{mid}}=\kappa\sqcup\{\ast\}.
```

The tagged disjoint union has a left index for every $`k\in\kappa`$, including $`k_0`$, and one right index $`\ast`$, from a one-point set, for $`z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L47-L47)

```lean
/-- The basis index set of V_ϱ = X₀ ⊕ ⟨z⟩: the indices κ of X₀ and one more for z. -/
abbrev Shape.MiddleIndex := 𝔰.κ ⊕ Unit
```
