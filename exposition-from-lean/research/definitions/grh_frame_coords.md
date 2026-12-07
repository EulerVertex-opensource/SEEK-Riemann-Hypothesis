---
type: definition
title: "Coordinates in a finite adelic frame"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameCoords"
  module: "Lib.Shimura.Uniformisation.ModuliPoint"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/ModuliPoint.lean"
  lines: "69-70"
  statement_hash: "11fb2bc98481"
  proof_hash: "df6e703a4e42"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite index set, and write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$ with respect to its ring of integers $`\mathcal O_E`$. For each invertible $`n\times n`$ matrix $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$, we write $`y\mapsto g^{-1}y`$ for the $`E`$-linear map $`E^n\to\mathbb A_{E,f}^n`$ defined as follows. Let $`\iota\colon E\to\mathbb A_{E,f}`$ be the canonical $`E`$-algebra map. For $`y\in E^n`$ and $`i\in n`$, set

```math
(g^{-1}y)_i=\sum_{j\in n}(g^{-1})_{ij}\,\iota(y_j).
```

The defining composition applies $`\iota`$ to each coordinate and then multiplies the resulting column vector on the left by the underlying matrix of $`g^{-1}`$. The matrix multiplication map is $`\mathbb A_{E,f}`$-linear, and its scalars are restricted to $`E`$ via $`\iota`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/ModuliPoint.lean#L69-L70)

```lean
/-- The coordinates in the adelic frame g: the E-linear map y ↦ g⁻¹y from Eⁿ to n-tuples of finite
adeles. -/
noncomputable def frameCoords :=
  g⁻¹.1.mulVecLin.restrictScalars E ∘ₗ (Algebra.linearMap ..).compLeft n
```
