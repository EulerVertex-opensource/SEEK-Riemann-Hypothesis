---
type: definition
title: "Shape of a Hermitian Space with a Distinguished Index"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "18-18"
  statement_hash: "bccf2d73f2fe"
  proof_hash: "bccf2d73f2fe"
---

## Statement

A shape $`\mathfrak s`$ consists of a natural number $`\varrho\in\mathbb N`$, which counts hyperbolic planes and may be zero, a finite index set $`\kappa`$ for the summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. The distinguished index forces $`\kappa`$ to be nonempty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L18-L18)

```lean
/-- The shape of a hermitian space with ϱ hyperbolic planes, a summand X₀ and a vector z: the
number ϱ, a finite index set κ for X₀, and one index k₀ in κ. -/
structure Shape where (ϱ : ℕ) (κ : Type) [fintypeIndex : Fintype κ] (k₀ : κ)
```
