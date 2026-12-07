---
type: definition
title: "Matrix logarithm integral"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native, restored-from-nodes]
formal:
  system: lean4
  decl: "logOneAdd"
  module: "Lib.General.LinearAlgebra.FramedCoefficient"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/FramedCoefficient.lean"
  lines: "42-42"
  statement_hash: "2463c5b43fb6"
  proof_hash: "3e381579434c"
---

## Statement

Let $`n`$ be a finite index type, possibly empty, and let $`X\in\mathbb C^{n\times n}`$. Define the matrix $`\mathrm{log\,increment}(X)\in\mathbb C^{n\times n}`$ by

```math
\mathrm{log\,increment}(X)=\int_0^1 (I+sX)^{-1}X\,ds.
```

Here $`s`$ is real, $`sX`$ uses the real scalar action on complex matrices, $`I`$ is the identity matrix, and the product with $`X`$ is matrix multiplication. The total matrix inverse is the usual inverse at invertible matrices and the zero matrix at singular matrices. The integral is the matrix-valued Lebesgue interval integral, which is defined to be the zero matrix if the integrand is not interval-integrable. The definition applies to every $`X`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/FramedCoefficient.lean#L42-L42)

```lean
/-- The matrix ∫₀¹ (1+sX)⁻¹X ds, the logarithm of 1+X for small X. -/
def logOneAdd (X : Matrix n n ℂ) := ∫ s in 0..1, (1 + s • X)⁻¹ * X
```
